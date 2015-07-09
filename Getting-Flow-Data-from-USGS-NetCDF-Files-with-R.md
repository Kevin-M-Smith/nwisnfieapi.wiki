# 1. Grab the national files.

Navigate to the directory on your local machine where you'd like to download the national files:

```
cd ~/ && mkdir usgs && cd usgs
```
 
Download national files using iCommands:

```
icd /nfiehydroZone/home/public/usgs
iget -rv national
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

and install __ncdf4__ and __parsedate__: 

```
install.packages(c('ncdf4', 'parsedate'))
```

# 4. Add this code. 

Add these bits of code to your script:

```
.SelectFiles <- function(dir, begin_utc, end_utc){
  begin_cst = parsedate::parse_iso_8601(begin_utc) - (6 * 3600)
  begin_cst_day = base::as.Date(begin_cst, unit = "day")
  
  end_cst = parsedate::parse_iso_8601(end_utc) - (6 * 3600)
  end_cst_day = base::as.Date(end_cst, unit = "day")
  
  dates <- seq(begin_cst_day, end_cst_day,  by = "day")
  
  dir_builder <- function(date){
    paste0(dir, date, "/national_", date, ".nc") 
  }
  
  return(unlist(lapply(dates, dir_builder)))
}
```

```
.GetFlowFromFileForStation <- function(file, stationid) {
  
  times <- NA
  flows <- NA
  
  if (file.exists(file)) {
    nc <- ncdf4::nc_open(filename = file)
    stations <- ncdf4::ncvar_get(nc = nc, varid = "site_no")
    times <- ncdf4::ncvar_get(nc = nc, varid = "time")
    
    if (stationid %in% stations){
      matches <- which(stationid == stations)
      
      flows <- ncdf4::ncvar_get(nc = nc, varid = "v00060_value")[matches,]
      
      flows <- flows[rowSums(is.na(flows)) != ncol(flows), ]
      
      if(!is.null(dim(flows))){
        flows <- flows[1, ]
      }
      
    } else {
      flows <- rep(NA, length(times))
    }
    
    ncdf4::nc_close(nc = nc)
    
  } 
  
  return(cbind(times, flows))
}
```

```
GetFlowAtStation <- function(dir, station, begin_utc, end_utc, remove.na = TRUE) {
  
  files <- .SelectFiles(dir = dir, begin_utc = begin_utc, end_utc = end_utc)
  
  flows <- lapply(files, .GetFlowFromFileForStation, stationid = station)[[1]]
  
  if (remove.na) {
    flows <- flows[!is.na(flows[,2]),]
  }
  
  epoch <- base::as.POSIXct("1970-01-01 00:00:00", tz = "UTC")
  
  begin_utc_seconds <- base::as.numeric(
    base::difftime(time1 = base::as.POSIXct(begin_utc, tz = "UTC"), 
                   time2 = epoch, 
                   units="secs"
    )
  )
  
  end_utc_seconds <- base::as.numeric(
    base::difftime(time1 = base::as.POSIXct(end_utc, tz = "UTC"), 
                   time2 = epoch, 
                   units="secs"
    )
  )
  
  
  flows <- flows[which(flows[, 1] >= begin_utc_seconds),]
  flows <- flows[which(flows[, 1] < end_utc_seconds),]
  
  return(flows)
}

```

# 5. Set up your query...

Remember the directory where you downloaded the data too?

(Keep the trailing slash...)
```
dir <- "~/usgs/national/"
```

Make strings out of your start and end dates in YYYY-MM-DD HH:MM:SS (__UTC / GMT__) format, like so: 
```
begin <- "2015-06-12 22:16:18"
end <- "2015-07-05 05:16:18"
```

Pick a station using string of full station ID: 
```
station <- "06809900"
```

Now get your flows: 
```
flows <- GetFlowAtStation(dir = dir, station = station, begin_utc = begin, end_utc = end)
```

You can preview the results: 
```
head(flows)
```
```
          times flows
[1,] 1434148200 10900
[2,] 1434149100 11000
[3,] 1434150000 11000
[4,] 1434150900 11100
[5,] 1434151800 11100
[6,] 1434152700 11200
```

Or plot them:

``` 
plot(flows)
```

__N.B. Times are given in seconds since 1970-01-01 00:00:00, flows are in cfs__

You can convert back to POSIX dates like so:
```
as.POSIXct(flows[,1], origin = "1970-01-01 00:00:00")
```

```
 [1] "2015-06-12 18:30:00 EDT" "2015-06-12 18:45:00 EDT" "2015-06-12 19:00:00 EDT"
 [4] "2015-06-12 19:15:00 EDT" "2015-06-12 19:30:00 EDT" "2015-06-12 19:45:00 EDT"
 [7] "2015-06-12 20:00:00 EDT" "2015-06-12 20:15:00 EDT" "2015-06-12 20:30:00 EDT"
[10] "2015-06-12 20:45:00 EDT" "2015-06-12 21:00:00 EDT" "2015-06-12 21:15:00 EDT"
[13] "2015-06-12 21:30:00 EDT" "2015-06-12 21:45:00 EDT" "2015-06-12 22:00:00 EDT"
[16] "2015-06-12 22:15:00 EDT" "2015-06-12 22:30:00 EDT" "2015-06-12 22:45:00 EDT"
[19] "2015-06-12 23:00:00 EDT" "2015-06-12 23:15:00 EDT" "2015-06-12 23:30:00 EDT"
[22] "2015-06-12 23:45:00 EDT" "2015-06-13 00:00:00 EDT" "2015-06-13 00:15:00 EDT"
[25] "2015-06-13 00:30:00 EDT" "2015-06-13 00:45:00 EDT" "2015-06-13 01:00:00 EDT"
[28] "2015-06-13 01:15:00 EDT" "2015-06-13 01:30:00 EDT" "2015-06-13 01:45:00 EDT"
```