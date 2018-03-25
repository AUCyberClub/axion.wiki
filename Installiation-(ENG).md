## :white_check_mark: Installiation With Script

- Download Installiation.sh  
  
    ```bash 
      bash <(curl https://raw.githubusercontent.com/AUCyberClub/axion/semarnek-patch-1/Installiation.sh)
    ```      
- Run Intalliation.sh on terminal  
    ```bash 
      ./Installiation.sh
    ```  
##  :wrench: Manually Install

- Download Git, Binwalk, Exiftool, Volatility and Pip
    ```bash
      sudo apt-get install git binwalk exiftool volatility python-pip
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