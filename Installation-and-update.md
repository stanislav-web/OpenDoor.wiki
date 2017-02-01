### Install

At the moment, the package can be installed from this repository.
Now being tested, and the next will be published in other sources, such as Pypi.


Clone repo. `master` - is the most actual branch which always has the latest updates
```
git clone -b master https://github.com/stanislav-web/OpenDoor.git
```

Install dependencies (can run without sudoer)
```
sudo pip install -r requirements.txt
chmod +x opendoor.py
```

Also, you have to install `socksipy` package if you'll use socks as proxy in future
```
sudo apt-get install python-socksipy
```

### Update

You have an update a package using `git pull origin master` inside or run integrate process from interface:
```
python opendoor.py --update
```
![GNU General Public License](images/update.jpg)

Thats all! Try your fist launch
```
python opendoor.py -h
```