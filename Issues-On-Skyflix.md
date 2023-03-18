### Issues/Bugs 🐜

Yeah I Know there are issues in the Skyflix which kinda is bad. Okay here is the list.

### Pytube error
First let's talk about the pytube Error can't access video data. You get this error when you try to sign in. The reason why this happened is because I use Pytube in my Skyflix to get the video data and download the video with it, and for some reason it fails sometimes. To fix this just re-run the program.

```
raise exceptions.PytubeError(
pytube.exceptions.PytubeError: 
Exception while accessing title of https://youtube.com/watch?v=XXXXXXXXXXX.
Please file a bug report at https://github.com/pytube/pytube
```

### Can't open video file
This is a error that happens when a video has some charters excluded in the title. It has a algorithm that opens the video. If there is a problem report it to me! Pls do not download videos with emojis!

### AttributeError: 'NoneType' object has no attribute 'span'
This is a pytube error. To solve this go to [link](https://github.com/pytube/pytube/issues/1499) to solve it.

its already fixed : https://github.com/pytube/pytube/issues/1498.

look for the answer of dark9ive. i cite here to the team to close the duplicated issue.

Solution that worked for me:

simply modifying {home}/.local/lib/python3.7/site-packages/pytube/cipher.py
Line 411

transform_plan_raw = find_object_from_startpoint(raw_code, match.span()[1] - 1)
to

transform_plan_raw = js

```    
    transform_plan_raw = find_object_from_startpoint(raw_code, match.span()[1] - 1)
                                                               ^^^^^^^^^^
AttributeError: 'NoneType' object has no attribute 'span'```
