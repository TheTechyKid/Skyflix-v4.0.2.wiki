### Issues/Bugs 🐜

Yeah I Know there are issues in the Skyflix which kinda is bad. Okay here is the list.

### Pytube error
First let's talk about the pytube Error can't access video data. You get this error when you try to sign in. The reason why this happened is because I use Pytube in my Skyflix to get the video data and download the video with it, and for some reason it fails sometimes. To fix this just re-run the program.

### Can't open video
This is a error that happens when a video has some charters excluded in the title. It has a algorithm that opens the video. If there is a problem report it to me! Btw here is the algorithm.

`"""Play the video."""
    charters = ["|", "'", "?", ",", ":", "~", "#", "$", "%", "^", "/", '"']
    AppMain.downloadVid(url)
    title = AppMain.getTitle(url=url)
    for x in range(len(charters)):
        title = title.replace(charters[x], "")
    print(title)
    os.startfile(f"{title}.mp4")
        `

