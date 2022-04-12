- A developer pushes to the main branch on GitHub
- A new push to main invokes the GitHub Actions
- Within .github/workflows/* the files are run:
    - .github/workflows/testing is invoked on pull-request to develop or main 
        - Build and run tests on GitHub Action 
    - github/workflows/docker-image is invoked on push to main
        - Here the docker/docker-compose is setup, where we build and push images for the web application and the simulator API.
    - github/workflows/deploy is invoked upon a new realease
        - Build and push App + API and ssh into virtual machine at digital ocean. 
- In Digital Ocean we use Vagrant to spin up a Droplet (virtual machine) 
- On the Droplet we use a docker-compose file to spin up 5 containers: 
    - Grafana
    - Prometheus 
    - MiniTwit Application 
    - Api 
    - Database
- A volume has been mounted onto the database, to ensure the data. E.g., if the droplet goes down. 




![devops_2 (1)](https://user-images.githubusercontent.com/46317353/162951360-4613a6ae-6068-434c-a5df-2527ac8376a0.jpg)