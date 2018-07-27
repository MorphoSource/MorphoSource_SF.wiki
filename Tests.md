# MorphoSource Tests
MorphoSource's tests are written in RSpec and are located in the spec directory.

## To Run the Tests:
### 1. From the command line:
Navigate to morphosource-vagrant and run the following commands:
```
    vagrant ssh
    cd /vagrant/MorphoSource_SF/
    rails hydra:test_server
```
### 2. From a new tab:
Navigate to morphosource-vagrant and run the following commands:
```
    vagrant ssh
    cd /vagrant/MorphoSource_SF/
```
To run all tests in spec:
```
    rspec spec
```
To run a single test file:
```
    rspec spec/filename
```
## Troubleshooting
### Common Error Messages:
Faraday::ConnectionFailed:
* Check to make sure that you have started your test server.

not a file: "/opt/firefox/firefox"
* Firefox is not installed on your Vagrant machine. Follow the instructions below. 

## Install Firefox

### 1. From your browser: 
* download [Firefox](https://download.mozilla.org/?product=firefox-latest-ssl&os=linux64&lang=en-US) to morphosource-vagrant/downloads. 

### 2. From the command line: 
Navigate to morphosource-vagrant and run the following commands:
```
    vagrant ssh
    cd /vagrant/downloads
    tar xjf firefox-61.0.1.tar.bz2 (your filename may be different)
    sudo mv firefox /opt/firefox
```