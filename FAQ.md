> _What is Matchering?_

This is an open source automated audio matching and mastering algorithm.

> _Why does my track need it?_

Your **TARGET** track will have the same power, *frequency color* and stereo width as any **REFERENCE** track after this processing. Also your track will be mastered with the **REFERENCE** track's mastering settings.

> _What music styles does your algorithm work best with?_

Our algorithm works well with almost all music genres and styles (especially EDM), with the exception of experimental music with a very specific **[musical form](https://en.wikipedia.org/wiki/Musical_form)**.

> _Do you have any video showing how to use it?_

Sure, here you go:

[![Usage Video](http://img.youtube.com/vi/uK93kOWCyMI/0.jpg)](http://www.youtube.com/watch?v=uK93kOWCyMI "How (not) to Use It")

> _How can I try it without a local installation?_

Please, watch the video:

[![Without Installation Video](http://i3.ytimg.com/vi/Aw0nH6QqAck/hqdefault.jpg)](https://www.youtube.com/watch?v=Aw0nH6QqAck "Matchering WITHOUT Installation")

> _How should I prepare my audio before Matchering?_

First of all: your **TARGET** audio should not be clipped. You should leave some headroom about -3 or -6 dB. It is recommended that you load the **TARGET** audio file with the highest possible quality, for e.g. WAV 44100 Hz with 24 or 16 bits. We also recommend that you do not use data processing on the master bus (for e.g. limiters, maximizers, equalizers, etc.).

> _How can I change Matchering settings?_

You can change it by loading another **REFERENCE** track.

> _Do you have a video explaining how it works?_

Sure, here you go, but there are a lot of complex stuff:

[![Explanation Video](http://img.youtube.com/vi/pHYQpIBDVzg/0.jpg)](http://www.youtube.com/watch?v=pHYQpIBDVzg "How It Works")

> _How do I choose the right **REFERENCE**?_

It's up to you, but we can recommend something: The **REFERENCE** track should have the same genre and style as the **TARGET** track. Also, for a perfect experience, the root key of the **REFERENCE** track must be the same as the root key of the **TARGET** track. Check the structures of the **TARGET** and the **REFERENCE** tracks, for perfect results they should contain similar layers.

> _Does Matchering have a paper?_

Please read **[this habr article](https://habr.com/ru/post/709120/)**.

> _My results aren't as cool as I thought they would be..._

In order for our algorithm to work properly, your track must be well **[arranged](https://en.wikipedia.org/wiki/Arrangement)** and **[mixed](https://en.wikipedia.org/wiki/Audio_mixing)**.

> _I received an error message during processing, what should I do?_

Read the error message and fix your files.

> _Something is not displayed on the web page or is not working correctly, what should I do?_

Update your browser. Use the latest version of **[Chrome](https://www.google.com/dl/)** or **[Firefox](https://www.mozilla.org/firefox/download/thanks/)**.

> _Why didn't my mono **TARGET** track get as wide as the **REFERENCE** track?_

Your **TARGET** track should have some stereo information to process it. If it's pure mono, there's nothing to process.

> _Are there any usage restrictions?_

No, you can use your **Match**ered tracks wherever you want.

> _Does it use a neural network?_

No, and we consider it an advantage in this case. This shows what pure digital signal processing can do without any black boxes.