Notes

* Concat videos:  ./ffmpeg -i "concat:intermediate1.ts|intermediate2.ts" -c copy -bsf:a aac_adtstoasc tsmerge.mov
* Convert to intermediate stream without reencoding:  ./ffmpeg -i QID.MOV -c copy -bsf:v h264_mp4toannexb -f mpegts intermediate2.ts
* Reencode audio: ./ffmpeg -i postroll720p.mov -c:v copy -c:a libvo_aacenc -b:a 200k newaudio-post-200.mov
* [Change Frequency](http://superuser.com/questions/292833/how-to-change-audio-frequency) - ffmpeg -i input.mp4 -af asetrate=44100*3/4,atempo=4/3 output.mp4
    * ffmpeg -i ./input.mp3 -filter:a "asetrate=r=48K" -vn ./output.mp3
    * Don't reencode video - ./ffmpeg -i preroll720p.mov -c:v copy -af asetrate=44100 newpitch-pre-200.mov