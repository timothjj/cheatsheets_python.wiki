Standard shutil



Example from [Documents/KM/dedup_directory_by_md5.ipynb](Documents/KM/dedup_directory_by_md5.ipynb)

`# Move duplicate files to folder for shredding using shutil and random (to deal with duplicate file names)`

`shredder = "/Users/timjackson/Documents/shredder"`

`for i in range(len(values)):`

`    try:`

`        if os.path.isfile(values[i]):`

`            shutil.move(values[i], shredder)`

`        else:`

`            number = str(int(random.random()*100000000000000000))`

`            renamed = os.rename(values[i], (values[i]+number))`

`            shutil.move(renamed, shredder)`

`    except:`

`        pass`


