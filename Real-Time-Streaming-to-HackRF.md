Step 1: Create FIFO for GPS Simulation Data
```
mkfifo gpsstream
```
Step 2: Invoke GPS Simulator with current ephemeries file and current time/date and stream to FIFO
```
./gps-sdr-sim -e brdcXXXX.17X -l 50.059330, 0.008319,100 -b 8 -T now -i -o gpsstream
```
Alternatively
```
./gps-sdr-sim -e brdcXXXX.17X -l 50.059330, 0.008319,100 -b 8 -T $(date -u +%Y/%m/%d,%H:%M:%S) -i -o gpsstream
```
* GPS-SDR-SIM only accepts the input variable as UTC time for "-t" [option](https://github.com/osqzss/gps-sdr-sim/blob/4733b8a42d0151f9358c8df0c14b9695a1b62c92/gpssim.c#L1834)
* Here is details of function [date2gps](https://github.com/osqzss/gps-sdr-sim/blob/4733b8a42d0151f9358c8df0c14b9695a1b62c92/gpssim.c#L173)
* To see the current UTC time/date, you can execute the command:
```
date -u +%Y/%m/%d,%H:%M:%S
```
Step 3: Broadcast GPS Simulation Data from FIFO
```
hackrf_transfer -t ./gpsstream -f 1575420000 -s 2600000 -a 1 -x 0
```