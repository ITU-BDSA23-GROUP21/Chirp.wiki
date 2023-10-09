In order to trigger a new release / deployment to azure, you need to push a tag to git. To do so, run the following commands in the terminal:

* git tag -a [TAG] -m '[DESCRIPTION]'
* git push origin --tags

i.e.

* git tag -a v2.0.0 -m 'First release of Chirp 2...'
* git push origin --tags

To see the existing tags (in order to get new release number), run 
* git tag -l