# 1. Grab the national files.

Navigate to the directory on your local machine where you'd like to download the national files:

```
cd usgs
```
 
Download national files using iCommands:

```
icd /nfiehydroZone/home/public/usgs
iget -rv usgs/national
```

# 2. Install Dependencies
In the Ubuntu terminal: 

```
sudo apt-get update
sudo apt-get install r-base r-base-dev netcdf-bin libnetcdf-dev udunits-bin
```

# 3. Install R Libraries

If you'd like to install site-wide libraries, you'll need to be super user: 

Open R __as a super user__

```
sudo R
```

__...or normally.__

```
R
```

