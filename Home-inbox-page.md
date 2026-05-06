https://github.com/rananisarsb51214-web/Extension-chrome-.wiki.git# Step 1: create new repo
gh repo create extension-chrome-ai --public

# Step 2: clone it
git clone https://github.com/rananisarsb51214-web/extension-chrome-ai.git

cd extension-chrome-ai# copy all extension files into this folder

git add .
git commit -m "Initial commit - AI Chrome Extension"
git push -u origin main# clone wiki
git clone https://github.com/rananisarsb51214-web/Extension-chrome-.wiki.git

# copy files manually into new repo folder
cp -r Extension-chrome-.wiki/* extension-chrome-ai/chrome://extensions/
Enable Developer Mode
Load unpacked → select extension-chrome-ai