1. Run ubuntu instance
1. Run Docker install (https://github.com/ponyopoppo/isucon-tools/wiki/Docker-install-in-Ubuntu-18.04)
1. Run following commands
```
# Clone reposiotry
git clone git@github.com:ponyopoppo/isucon6-final.git
cd isucon6-final/webapp
ln -s docker-compose-nodejs.yml docker-compose.yml
docker-compose up --build -d

# Bench
# Go install (https://github.com/golang/go/wiki/Ubuntu)
sudo add-apt-repository ppa:longsleep/golang-backports
sudo apt update
sudo apt install golang-go

export GOPATH=$HOME/go
export PATH=$PATH:$GOPATH/bin
echo "export GOPATH=$HOME/go" >> ~/.profile
echo "export PATH=$PATH:$GOPATH/go" >> ~/.profile

# Get all dependencies
cd $HOME/isucon6-final/bench
go get -u github.com/jteeuwen/go-bindata/...
go get -u github.com/Songmu/timeout
go get -u github.com/isucon/isucon6-final
go get -u github.com/andybalholm/cascadia
go get -u github.com/PuerkitoBio/goquery
go get -u github.com/mitchellh/go-homedir
go get -u golang.org/x/text
go get -u golang.org/x/net

# Since x/net/lex/httplex file is moved to x/net/http/httpguts, fix imports
for FILE in transport.go transfer.go server.go http.go h2_bundle.go; do echo $FILE; sed -i "s|lex/httplex|http/httpguts|g" ../../go/src/github.com/isucon/isucon6-final/bench/http/${FILE} && sed -i "s|httplex|httpguts|g" ../../go/src/github.com/isucon/isucon6-final/bench/http/${FILE}; done

# Generate bin data
cd ~/go/src/github.com/isucon/isucon6-final/bench/seed/
go-bindata -pkg seed data/stool.json data/stars.json data/isu.json data/star.json data/www.json
cd -

make

# How to run bench
# Local
./local-bench -urls=https://127.0.0.1:443 -timeout 30
```
