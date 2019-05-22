ruby -e "$(curl -fsSL "https://raw.githubusercontent.com/Homebrew/install/master/install)" # Installs HomeBrew

### Brew

**brew install https://raw.githubusercontent.com/go-swagger/homebrew-go-swagger/812897ee019f4ce021183110e1d05d801ea194ee/go-swagger.rb** # Install specific version from raw version file

**brew upgrade https://raw.githubusercontent.com/go-swagger/homebrew-go-swagger/812897ee019f4ce021183110e1d05d801ea194ee/go-swagger.rb** # Upgrade to a specific version from raw version file

brew cask  # Installs Cask if it's not there otherwise shows all commands

brew cask install app-name

brew cask reinstall -f https://raw.githubusercontent.com/homebrew/homebrew-cask/28143da5bb1559f734221b6ad6e3cb5b7ab0153f/Casks/virtualbox.rb # Reinstalls to a specific version from raw version file

brew cask uninstall app-name

brew cask search app-name

brew cask cleanup