Welcome to the ijkplayer wiki!  <br/>
<br/>
使用 bilibili_player 分支<br/>
功能:实现缓慢的累计追帧,核心靠options?.setPlayerOptionIntValue(600, forKey: "max_cached_duration")这个值做保证,追帧到600就不再追<br/>
ios端编译: <br/>
cd ijkplayer  <br/>
./init-ios.sh  <br/>
./init-ios-openssl.sh  <br/>
cd ios  <br/>
./compile-openssl.sh clean  <br/>
./compile-ffmpeg.sh clean   <br/>
./compile-openssl.sh all   <br/>
./compile-ffmpeg.sh all  <br/>
用 Xcode 開啟 ios/IJKMediaPlayer/IJKMediaPlayer.xcodeproj <br/>
<br/>
配置参数如下:<br/>
#if DEBUG  <br/>
IJKFFMoviePlayerController.setLogLevel(k_IJK_LOG_DEBUG) <br/>
IJKFFMoviePlayerController.checkIfFFmpegVersionMatch(true) <br/>
#else  <br/>
IJKFFMoviePlayerController.setLogLevel(k_IJK_LOG_INFO)  <br/>
#endif  <br/>
let options = IJKFFOptions.byDefault()<br/>
options?.setOptionIntValue(500, forKey: "analyzemaxduration", of: kIJKFFOptionCategoryFormat)<br/>
options?.setOptionIntValue(1024 * 16*3, forKey: "probesize", of: kIJKFFOptionCategoryFormat)<br/>
options?.setOptionIntValue(1, forKey: "flush_packets", of: kIJKFFOptionCategoryFormat)<br/>
options?.setOptionIntValue(0, forKey: "http-detect-range-support", of: kIJKFFOptionCategoryFormat)<br/>
options?.setOptionValue("tcp", forKey: "rtsp_transport", of: kIJKFFOptionCategoryFormat)<br/>
options?.setOptionIntValue(1, forKey: "rtmp_buffer", of: kIJKFFOptionCategoryFormat)<br/>
options?.setOptionIntValue(1000, forKey: "rtmp_buffer_size", of: kIJKFFOptionCategoryFormat)<br/>

options?.setOptionIntValue(1, forKey: "enable-accurate-seek", of: kIJKFFOptionCategoryPlayer)<br/>
options?.setOptionIntValue(1, forKey: "framedrop", of: kIJKFFOptionCategoryPlayer)<br/>
options?.setOptionIntValue(0, forKey: "videotoolbox", of: kIJKFFOptionCategoryPlayer)<br/>
options?.setOptionIntValue(1, forKey: "mediacodec-hevc", of: kIJKFFOptionCategoryPlayer)<br/>
options?.setOptionIntValue(0, forKey: "mediacodec", of: kIJKFFOptionCategoryPlayer)<br/>
options?.setOptionIntValue(0, forKey: "mediacodec-auto-rotate", of: kIJKFFOptionCategoryPlayer)<br/>
options?.setOptionIntValue(0, forKey: "mediacodec-handle-resolution-change", of: kIJKFFOptionCategoryPlayer)<br/>
options?.setOptionIntValue(1, forKey: "fast", of: kIJKFFOptionCategoryPlayer)<br/>

options?.setCodecOptionIntValue(0, forKey: "skip_loop_filter")<br/>
options?.setCodecOptionIntValue(1, forKey: "skip_frame")<br/>
<br/>
<br/>
//isLive表示是直播还是点播<br/>
if (isLive) {<br/>
    // Param for living<br/>
    options?.setPlayerOptionIntValue(600, forKey: "max_cached_duration")<br/>
    options?.setPlayerOptionIntValue(1, forKey: "infbuf")<br/>
    options?.setPlayerOptionIntValue(0, forKey: "packet-buffering")<br/>
} else {<br/>
    // Param for playback<br/>
    options?.setPlayerOptionIntValue(0, forKey: "max_cached_duration")<br/>
    options?.setPlayerOptionIntValue(0, forKey: "infbuf")<br/>
    options?.setPlayerOptionIntValue(1, forKey: "packet-buffering")<br/>
}<br/>