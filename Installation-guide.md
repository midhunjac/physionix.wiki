# Hardware:

* Raspberry Pi


   This project is built on Raspberry Pi 3B and we have not tested the application for other models. However, the application should work fine on other models too. 


* EMG sensor


   The application originally uses Seeed Grove EMG Detector. You can buy this [here](https://wiki.seeedstudio.com/Grove-EMG_Detector/).

* Grove base hat for Raspberry Pi.


   To interface the EMG sensor with the raspberry pi, use a ADC. We have used Seeed grove base hat for raspberry pi. Get one for yourself [here](https://wiki.seeedstudio.com/Grove_Base_Hat_for_Raspberry_Pi/). This one interfaces with raspberry pi with a I2C channel.



# Software setup


**1. Clone the Physionix repository**

    git clone https://github.com/satanb4/physionix

**2. Install dependencies**

__We know this can get boring. Let us do it for you.__


    cd physionix


    installdependencies.sh

**3. Build away !!** 😄


    cmake .
    make

**4. Enough work. Start working out**💪

If the build is successful, you will have an executable in the directory called **physionix**. Give it a try !!

    ./physionix


