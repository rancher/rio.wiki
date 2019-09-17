Thanks for helping to make Rio awesome! 

## Installation

#### Rio Controller

The majority of the code and functionality runs in the rio controller. When you do a `rio install` this pod is included in the install, and you can see its logs by running `rio systemlogs`. For local development you will instead run this controller locally. 

1. Fork and clone rio
2. Setup a kubernetes cluster, preferably with [k3s](https://github.com/rancher/k3s)/[k3d](https://github.com/rancher/k3d)
3. `go build -i main.go` with environment variables KUBECONFIG and CATTLE_DEV_MODE=30

This will install everything and run your controller. Now you can follow the quick start guide in the main readme to run an app. 


#### Rio CLI

This is the primary method of interacting with Rio. You can develop on the controller using a standard release. If you are making changes to the cli and want to build and use locally: 

1. Fork and clone rio
2. `go build -i -o bin/rio cli/main.go`
3. `./bin/rio help`


## Notes

Run go generate before any change that affects controllers or the stack

## Tests

#### Unit

* `go test ./...`

#### Validation

* Setup virtualenv and enter it
* `pip install -r requirements.txt`
* `pip install tox`
* `cd tests`
* Run suite with `tox`
* Run single tests with `tox -- -x validation/test_export.py` or `pytest -k test_service_export_image`
