Thanks for helping to make Rio awesome! 

## Installation

#### Rio Controller

The majority of the code and functionality runs in the rio controller. When you do a `rio install` this pod is included in the install, and you can see its logs by running `rio systemlogs`. For local development you will instead run this controller locally. 

1. Fork and clone rio
2. Setup a kubernetes cluster, preferably with k3s/k3d
3. `go build -i main.go` with environment variables KUBECONFIG and CATTLE_DEV_MODE=30

This will install everything and run your controller. Now you can follow the quick start guide in the main readme to find pods or run an app. 


#### Rio CLI


1. Fork and clone rio
2. `go build -i cli/main.go`


## Notes

Run go generate before any change that affects controllers or the stack
