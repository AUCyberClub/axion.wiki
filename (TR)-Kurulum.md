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

- John Jumbo'yu indirin
    ```bash
      wget http://download.openwall.net/pub/projects/john/contrib/linux/john-1.7.9-jumbo-5-Linux-x86-64.tar.gz
    ```

- tar Arşivini çıkartın
    ```bash
      tar -xvf john-1.7.9-jumbo-5-Linux-x86-64.tar.gz
    ```

- Binary klasörünü taşıyın ve yeniden adlandırın
    ```bash
      mv john-1.7.9-jumbo-5-Linux-x86-64/run ./john_files
    ```

- Gerekli izinleri verin ve eski dosyaları silin
    ```bash
      chmod +x john_files/*
      rm -rf john-1.7.9-jumbo*
    ```