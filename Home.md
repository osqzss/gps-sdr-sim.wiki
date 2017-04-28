Welcome to the gps-sdr-sim wiki!
for use of gps-sdr-sim by HackRF One  It should be noted to:
Because hackrf is 8-bit then :
The user motion can be specified in either dynamic or static mode:
> gps-sdr-sim -e brdc3540.14n -u circle.csv

> gps-sdr-sim -e brdc3540.14n -g triumphv3.txt

> gps-sdr-sim -e brdc3540.14n -l 30.286502,120.032669,100

Convert to : 

> gps-sdr-sim -e brdc3540.14n -u circle.csv **-b 8**

> gps-sdr-sim -e brdc3540.14n -g triumphv3.txt **-b 8**

> gps-sdr-sim -e brdc3540.14n -l 30.286502,120.032669,100 **-b 8**