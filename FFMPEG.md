Notes

* Concat videos:  ./ffmpeg -i "concat:intermediate1.ts|intermediate2.ts" -c copy -bsf:a aac_adtstoasc tsmerge.mov
* Convert to intermediate stream without reencoding:  ./ffmpeg -i QID.MOV -c copy -bsf:v h264_mp4toannexb -f mpegts intermediate2.ts
* Reencode audio: ./ffmpeg -i postroll720p.mov -c:v copy -c:a libvo_aacenc -b:a 200k newaudio-post-200.mov