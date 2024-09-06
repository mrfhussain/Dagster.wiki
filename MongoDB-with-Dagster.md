## Creating asset to iterate through raw_ssip_df
```
import asyncio

@asset(group_name="ssip_data")
async def ssip_data_load_test(io_resource: ConfigurableResource):
    """
    Load test for the raw_ssip_df function.
    This asset is used to test readiness of the Pernis Optiflex infrastructure,
    and MongoDB's ability to handle the load of the raw_ssip_df
    when running in parallel with multiple databases.
    """
    tasks = []

    for i in range(1, 11):
        # Create a new configuration by updating the database name
        new_io_resource = MongoDBResource(host=io_resource.host, port=io_resource.port, database=f"dummy_{i}")

        # Create a task for the raw_ssip_df function with the new configuration
        tasks.append(raw_ssip_df(new_io_resource))

    # Run all tasks concurrently
    await asyncio.gather(*tasks)
```