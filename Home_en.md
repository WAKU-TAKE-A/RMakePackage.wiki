# How to make
(1) Install "Rtools".
  (add the path of "Rtools\bin")

(2) Make sure that the following files in the same folder.
  * _DESCRIPTION.txt (DESCRIPTION_FILE)
  * _INDEX.csv (INDEX_FILE)
  * _MakePackage.r
  * r files
  * rd files (If necessary)

(3) Fix properly the following files
  * _DESCRIPTION.txt (DESCRIPTION_FILE)
  * _INDEX.csv (INDEX_FILE)
    - Don't forget the description of the package itself.
    - Start a new line in the last line.

(4) Start R  by administrator.

(5) run _MakePackage.r

# Remark
* funcA.r, funcB.r and funcC.r are sample scripts for demo.
* To run once again, restart R after run remove.packages().

