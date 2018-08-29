Pour l'instalation d'un poste de développeur, il faut commencer par installer les dépendances suivantes

[Git](https://git-scm.com)  
[Ruby and Ruby Gems](https://rvm.io/rvm/install)  
[Jekyll](http://jekyllrb.com/) - `gem install jekyll`  
[Bundler](http://bundler.io/) - `gem install bundler` (mac users may need sudo)  

[NodeJS](http://nodejs.org) - use the installer.  
[Yarn](https://yarnpkg.com/en/docs/install) - follow installation instructions  
[GulpJS](https://github.com/gulpjs/gulp) - `npm install -g gulp` (mac users may need sudo)de

Une fois les dépendances installé, il faut installer les dépendances Ruby avec `bundle install`

Puis les dépendances nodejs `yarn install`

On peut ensuite lancer le projet en mode dev
`yarn start` ou build le site `yarn build`
