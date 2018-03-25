## :white_check_mark: Script İle Kurulum  

- Terminale aşağıdaki komutu girin :arrow_heading_down:  
    ```bash 
      bash <(curl https://raw.githubusercontent.com/AUCyberClub/axion/master/Installiation.sh)
    ``` 


## :wrench: Manuel Kurulum

- Git, Binwalk, Exiftool, Volatility ve Pip'i indirin
    ```bash
      sudo apt-get install git binwalk exiftool volatility python-pip
    ```

- Axion'u klonlayın 
    ```bash
      git clone https://github.com/AUCyberClub/axion.git
    ```

- Axion dizinine gidin
    ```bash
      cd axion
    ```

- Gerekli python kütüphanelerini indirin
    ```bash
      sudo pip install -r requirements.txt
    ```