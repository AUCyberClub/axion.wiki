## :white_check_mark: Installiation With Script

- Open the terminal and type the following command :arrow_heading_down:  
  
    ```bash 
      bash <(curl https://raw.githubusercontent.com/AUCyberClub/axion/master/Installiation.sh)
    ```      
 
##  :wrench: Manually Install

- Download Git, Binwalk, Exiftool, Volatility and Pip
    ```bash
      sudo apt-get install git binwalk exiftool volatility python-pip python-pexpect wget
    ```

- Clone the axion
    ```bash
      git clone https://github.com/AUCyberClub/axion.git
    ```

- Go inside the axion directory
    ```bash
      cd axion
    ```

- Install the required python libraries
    ```bash
      sudo pip install -r requirements.txt
    ```

- Download John Jumbo
    ```bash
      wget http://download.openwall.net/pub/projects/john/contrib/linux/john-1.7.9-jumbo-5-Linux-x86-64.tar.gz
    ```

- Extract tar file
    ```bash
      tar -xvf john-1.7.9-jumbo-5-Linux-x86-64.tar.gz
    ```

- Move and rename binary directory
    ```bash
      mv john-1.7.9-jumbo-5-Linux-x86-64/run ./john_files
    ```

- Give permissions and delete old files 
    ```bash
      chmod +x john_files/*
      rm -rf john-1.7.9-jumbo*
    ```