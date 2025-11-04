mkdir app-dev
cd app-dev 
git init
echo "# My first repository" > README.md 
git add README.md
git commit -m "Initial commit with README"
gh repo create app-dev --public --description "My first repository" --source=. --remote=origin
git push -u origin main
git checkout -b readme-edits echo "## My Favorite Series: Stranger Things 

**Genre:** Science fiction, horror, mystery 
**Created by:** The Duffer Brothers 

> 'Friends don’t lie.'

I love how the story blends 80s nostalgia with supernatural suspense!" >> README.md 
git add README.md
git commit -m "Add info about favorite series"
git push -u origin readme-edits 
gh pr create --title "Add info about favorite series" --body "Updated README to include details about my favorite series." --base main --head readme-edits
