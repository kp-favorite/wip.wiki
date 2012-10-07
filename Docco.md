Links:

 * http://jashkenas.github.com/docco/
 * https://github.com/mojombo/jekyll/wiki/Install

## For OSX

```text
# Install pygments

brew install python
export PATH="/usr/local/share/python:${PATH}"
easy_install pip
pip install --upgrade distribute
pip install pygments

# Node needs to be installed
sudo npm install docco -g
```


## Alternative

Havaing upgraded nodejs (and npm), I did this instead:
```
# Python needs to be installed
sudo easy_install Pygments

# install docco
npm install docco
```
