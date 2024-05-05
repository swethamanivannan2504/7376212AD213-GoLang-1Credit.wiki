## DAY 1 ##
1.successfully installed postman
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/df577e20-b2bb-4ee4-928b-7324727e2449)
2. a required Docker application has been installed successfully
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/347bf645-7f15-42db-a482-339ddcbb7b42)
3.VSCode Installed
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/adab44f8-9389-417b-b2b3-7b785b5e7255)
4.Golang has been installed and its version has been checked using  go version command
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/a4d28abe-0ae1-4758-a7d1-471436e23086)
and go extension installed
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/c5aca2c0-9e00-43dd-a53e-1c38bf463672)

## DAY 2 ## 
Step 1: created a directory named as http_server
step 2: created a go.mod file using command go mod init hellogohttp/m/v2 
step 3: created a main.go inside the http_server folder

package main

import (
	"fmt"
	"log"
	"net/http"
)

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Hello, World!")
	})
	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Swetha")
	})
	http.HandleFunc("/regnumber", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376212AD213")
	})

	http.HandleFunc("/department", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "AI&DS")
	})
	http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Black")
	})
	fmt.Printf("Server running (port=8080), route: http://localhost:8080/helloworld\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}

### ouput: ###
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/5563354f-4679-4893-a6e9-67d3d5647bd8)
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/7ace522b-8b9b-4411-88a3-00b6b7184b38)
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/e0341fbc-c69c-4407-a6dc-7a185536b30a)

### In postman: ###
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/bc33ad64-eb53-47eb-b9be-760f34e081c8)

 ### DOCKER ###
COMMAND USED:
docker version-to view the version
docker images - to view images
docker ps - to view container
docker run -idt nginx - to create container
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/65a63256-71b4-4865-8045-215c60611487)

IMAGE CREATION IN DOCKER:

#Create build stage based on buster image
FROM golang:1.16-buster AS builder

# Create working directory under /app
WORKDIR /app

# Copy over all go config (go.mod, go.sum etc.)
COPY go.* ./

# Install any required modules
RUN go mod download
# Copy over Go source code
COPY *.go ./

# Run the Go build and output binary under hello_go_http
RUN go build -o /hello_go_http

# Make sure to expose the port the HTTP server is using
EXPOSE 8080

# Run the app binary when we run the container
ENTRYPOINT ["/hello_go_http"]

![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/c2ea0452-bc55-4494-8f71-be9ce5932c37)
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/f27f776e-c333-4818-9dc8-c4faed302638)

MULTI STAGE:

FROM golang:1.16-buster AS builder

WORKDIR /app

COPY go.* ./

RUN go mod download

COPY *.go ./

RUN go build -o /hello_go_http
# Create a new release build stage
FROM gcr.io/distroless/base-debian10

# Set the working directory to the root directory path
WORKDIR /

# Copy over the binary built from the previous stage
COPY --from=builder /hello_go_http /hello_go_http

EXPOSE 8080

ENTRYPOINT ["/hello_go_http"]

![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/ab1b59c2-2922-4133-ab50-b02f9caae390)

image size reduced
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/6cb78c15-49f2-4c45-90db-ad9dc94cf364)
push multisatge image docker
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/aa6e9947-6d07-440e-92f0-69392f6a927c)
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/550efd10-cd35-474f-a42e-6a2fa19435b6)
![image](https://github.com/swethamanivannan2504/7376212AD213-GoLang-1Credit/assets/168891814/790781af-ede6-472c-9913-697e65958326)

