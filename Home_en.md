# How to make a package
(1) Install "Rtools".
  (add the path of "Rtools\bin")

(2) Make sure that the following files in the same folder.
  * _DESCRIPTION.txt
  * _INDEX.csv
  * _RMakePackage.r
  * r files
  * rd files (If necessary)

(3) Fix properly the following files
  * _DESCRIPTION.txt
  * _INDEX.csv
    - Don't forget the description of the package itself.
    - Start a new line in the last line.

(4) Start R by administrator.

(5) run _RMakePackage.r

![MyGIF](https://github.com/WAKU-TAKE-A/RMakePackage/wiki/img/how_to_use_RMakePackage.gif)

# Remark
* funcA.r, funcB.r and funcC.r are sample scripts for demo.
* To run once again, restart R after run remove.packages().