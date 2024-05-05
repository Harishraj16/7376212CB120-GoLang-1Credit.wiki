#Account Creation
Created an account in GitHub, LinkedIn & DockerHub with My personal mail ID

![Screenshot 2024-05-05 112940](https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/b65963e3-4c21-4912-a516-f1165b65f505)


Created a repo with a name called "7376212CB120-GoLang-1Credit"

<img width="674" alt="repo name" src="https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/91e589ae-9688-4b07-8ec7-29b37b7c92c1">

- Installed VSCode 
- Installed Golang and checked the version 
- typed "go version" in the terminal 
- Installed the Go extension in VSCode

- Installed Docker Desktop 

<img width="960" alt="docker desktop" src="https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/4449df2f-dcad-4717-aea6-381b779c57e5">

- Installed Postman 

<img width="960" alt="postman" src="https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/40922622-f7b8-4f7a-8625-688c845faa99">

-- but i like Bruno it is a open source API testing software I prefer Bruno over postman

<img width="960" alt="bruno" src="https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/22ae7254-75f8-479b-b0ef-5ce0a11a6d42">

# Http server Creation

first of all, just create a directory named http, 
then create the go.mod using 
the command "go mod init hellogohttp/m/v2"
now the go.mod file will be created

then create a main.go file 
inside that Declare the package name

"package main"

then import the necessary packages

import (
	"fmt"
	"log"
	"net/http"
)

create the main function inside that write the routes to the 
endpoints like "/","/name","/regnumber","/department","/color"

and then check for the erorr if there is no error then 
it proceeds to run the server

func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "helloworld")
	})

	http.HandleFunc("/name", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Harish Raj")
	})
	
	http.HandleFunc("/regnumber", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "7376212CB120")
	})

	http.HandleFunc("/department", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "CSBS")
	})

	http.HandleFunc("/color", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Black")
	})

	fmt.Printf("Server running (port=8080), route: http://localhost:8080/\n")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}
}


For testing purpose i use Bruno!

here i tested this http server code in browser for the endpoint name


<img width="959" alt="name endpoint" src="https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/1e1c4b2f-5e1e-4810-92f9-d846d01449a4">


now I tested this http server code in bruno for the endpoint regnumber

<img width="960" alt="regnumber" src="https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/f5935002-ccce-4e8d-8bf4-dfb3a72f9415">

# Docker

- docker images
- docker ps
- docker build -t 7376212cb120  .


# Dockerfile


FROM golang:1.16-buster AS builder
WORKDIR /app
COPY go.* ./
RUN go mod download
COPY *.go ./
RUN go build -o /hello_go_http
EXPOSE 8080
ENTRYPOINT ["/hello_go_http"]


<img width="441" alt="docker image rollnum" src="https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/18d42f5a-6a96-4897-b437-ade2781ffa49">

here our image size exceeds 800mb.
to reduce the size 
we need to rewrite the Dockerfile 

FROM golang:1.16-buster AS builder

WORKDIR /app

COPY go.* ./

RUN go mod download

COPY *.go ./

RUN go build -o /hello_go_http
FROM gcr.io/distroless/base-debian10
WORKDIR /
COPY --from=builder /hello_go_http /hello_go_http

EXPOSE 8080

ENTRYPOINT ["/hello_go_http"]

<img width="498" alt="revised" src="https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/22f41f6a-e806-4510-bce3-a381babe5264">

# Pushing My Image to the Docker Hub



<img width="958" alt="hub push" src="https://github.com/Harishraj16/7376212CB120-GoLang-1Credit/assets/97356861/b0f5619c-eb08-4cc7-9bf5-68fae8b91b10">