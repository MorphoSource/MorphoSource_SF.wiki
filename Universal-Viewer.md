Installing/Updating the Aleph Universal Viewer -

MorphoSource's fork of Universal Viewer is here: https://github.com/MorphoSource/universalviewer
and the fork of https://github.com/UniversalViewer/examples/ is here: https://github.com/MorphoSource/examples/
and the fork of PulUvRails is here: https://github.com/MorphoSource/pul_uv_rails/

1. Pull changes from https://github.com/UniversalViewer/universalviewer/ al branch  -> local al branch
2. Pull changes from https://github.com/UniversalViewer/examples/ al branch -> local al branch
3. In the terminal within universalviewer run:
     * `npm install`
     * `grunt build --dist`

4. Navigate to pul_uv_rails 'aleph' branch
     * check that bower.json contains:

       `"dependencies": {
    "universalviewer": "MorphoSource/universalviewer#al"
  }`
     * run `bower update`
          * this should update the following files:          
               + public/universalviewer/.bower.json
	       + public/universalviewer/Gruntfile.js
               + public/universalviewer/config.js
               + public/universalviewer/package-lock.json
	       + public/universalviewer/package.json
	       + public/universalviewer/tsconfig.json
          * and create the following files and directory, which should be removed: 
               + public/universalviewer/.gitignore
               + public/universalviewer/.npmignore
               + public/universalviewer/_ _tests_ _/
          * it will also delete all the files in the public/universalviewer/dist directory.
     * copy the dist directory from the universalviewer repository to public/universalviewer/dist
          * (it may be invisible in your editor because it is included in the .gitignore)
     * create a new public/universalviewer/dist/config.json file containing the following:
          ``` 
          {	
             "modules": {	
               "virtexCenterPanel": {	
                 "options": {	
                    "dracoDecoderPath": "./lib/"	
                 }	
                }	
               }	
             } 
     * commit and push changes to github
     * Hyrax should contain this line in the Gemfile: 
          ```
           gem 'pul_uv_rails', :git => 'https://github.com/MorphoSource/pul_uv_rails.git', :branch => 'aleph'
     * run `bundle install` or if pul_uv_rails has already been installed `bundle update pul_uv_rails`
     * restart the server if running
     * in your browser, empty cache if changes are not showing

           


