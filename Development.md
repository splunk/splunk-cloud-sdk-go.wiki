### Install development tools
* Install local development tools using `make install_local`
### Running a stubby server locally for testing
* Download the shared stubby Docker image using `jet load ssc-sdk-shared-stubby`
* Run the stubby server locally with `make stubby_local`
* Test by visiting http://localhost:8882/error in your browser. You should see `{"message":"Something exploded"}`
* NOTE: At the moment the stubby container does not fail gracefully, you may need to stop and rm all containers in another shell terminal using `docker stop $(docker ps -a -q)` and `docker rm $(docker ps -a -q)`
### Making updates to imported libraries
* This repo uses `dep` for dependency management
* If you have imported an outside library as part of your changes and are seeing errors when running `make vet` such as `cannot find package` you will need to update the dependencies using `make dependencies_update` which may regenerate the `Gopkg.*` files. Changes to the `Gopkg.*` should be commited along with your imports in code.