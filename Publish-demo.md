# How to publish a demo website 

## Process

### create gh-pages
(1st time you do this) if you don't have a branch called `gh-pages` yet, create it and clean it : 

> git checkout --orphan gh-pages

> git rm -rf .

### download wget64 

(if you use Windows) download wget64.exe version 1.19.1 here : https://eternallybored.org/misc/wget/

### start website in local
> rails s

### run following command
with wget64.exe in same folder :
> wget64.exe wget --limit-rate=200k --no-clobber --convert-links --random-wait -r -p -E -e robots=off -U mozilla -P site localhost:3000

### move files
 take the files in the folder `/site/localhost+3000/` and move them into your branch `gh_pages`

### git and see
commit, push see demo result at : https://he-arc.github.io/YC_Movies/

## Sources : 
* http://solutionoptimist.com/2013/12/28/awesome-github-tricks/
* http://www.kossboss.com/linux---wget-full-website 