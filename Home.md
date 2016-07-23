<h2>Welcome to the toolchain4 wiki!</h2>
<br/><br/>
<h2>**NEW!!**<br/><br/>
<h2>There is a docker image (1.22GB) based on ubuntu-x86:10.04 for this toolchain4 plus Telesphoreo</h2><br/>
Download from here https://mega.nz/#!jgJ23bRL!IC0hw8QDgJEH3RvfPGHK4Fij8dEV3MlX_Bn78WU8Zxs <br/>
import to docker using<br/>
cat toolchain4.tar.gz | docker import - toolchain4:ubuntu<br/>
or<br/>
docker import toolchain4.tar.gz toolchain4:ubuntu<br/><br/>
run docker using<br/>
docker run -t -i toolchain4:ubuntu bash<br/>
<br/><br/>
Ubuntu 10.10 releases are here
http://releases.ubuntu.com/10.10/
<br/>I used ubuntu-10.10-desktop-i386.iso (32 bit) in VMWare Fusion to test this toolchain
<br/><br/>
<h1>The pkg files should be put in /toolchain4/sdks/</h1>
<br/><br/>
If you want to <b>./toolchain.sh buildsys</b><br/>&nbsp;&nbsp;&nbsp;&nbsp;Download <a href="http://www.2shared.com/file/aLJSoCyd/iPhoneSDK4_2.html">iPhoneSDK4_2.pkg here</a> or <a href="http://www.mediafire.com/?4abcqifvbuvz373">here</a> 
<br/><br/>
If you want to <b>./toolchain.sh buildsys50</b><br/>&nbsp;&nbsp;&nbsp;&nbsp;
Download <a href="http://www.2shared.com/file/jy6OuLZu/iPhoneSDK5_0.html">iPhoneSDK5_0.pkg here</a> or <a href="http://www.mediafire.com/?n2ui80qplp73pl4">here</a> 
<br/><br/>
If you want to <b>./toolchain.sh buildsys43</b><br/>&nbsp;&nbsp;&nbsp;&nbsp;
Download <a href="http://www.2shared.com/file/WLNKkDws/iPhoneSDK4_3.html">iPhoneSDK4_3.pkg here</a> or <a href="http://www.mediafire.com/?u1u3eunj1thktu7">here</a>
<br/><br/>
If you want to <b>./toolchain.sh build313</b><br/>&nbsp;&nbsp;&nbsp;&nbsp;
Download <a href="http://www.2shared.com/file/nQ0LyW2f/iPhoneSDKHeadersAndLibs.html">iPhoneSDKHeadersAndLibs.pkg (that  is iPhoneSDK3.1.3) here</a> or <a href="http://www.mediafire.com/?w0ma1eks7cign20">here</a>
<br/>&nbsp;&nbsp;&nbsp;&nbsp;Download <a href="http://www.2shared.com/file/MyujtOVe/MacOSX105.html">MacOSX10.5.pkg here</a> or <a href="http://www.mediafire.com/?a36dh6d49e3at6p">here</a>
<br/><br/>
If you want to <b>./toolchain.sh build32</b><br/>&nbsp;&nbsp;&nbsp;&nbsp;Download <a href="http://www.2shared.com/file/5pueVAUR/iPhoneSDKHeadersAndLibs_32.html">iPhoneSDKHeadersAndLibs_32.pkg (that  is iPhoneSDK3.2) here</a> or <a href="http://www.mediafire.com/?48btkk3q26aqwvm">here</a> 
<br/>&nbsp;&nbsp;&nbsp;&nbsp;and <a href="http://www.mediafire.com/?a36dh6d49e3at6p">MacOSX10.5.pkg</a>
<br/><br/>

Old iPhone SDKs (requires developer account login)<br/>
<a href="http://developer.apple.com/ios/download.action?path=/iphone/iphone_sdk_3.1.3__final/iphone_sdk_3.1.3_with_xcode_3.2.1__snow_leopard__10m2003a.dmg">iPhone SDK 3.1.3 with XCode 3.2.1 for Snow Leopard (requires 10.6.0)</a><br/>
<a href="http://developer.apple.com/ios/download.action?path=/iphone/iphone_sdk_3.2__final/xcode_3.2.2_and_iphone_sdk_3.2_final.dmg">iPhone SDK 3.2 Final with Xcode 3.2.2 for Snow Leopard (requires 10.6.0)</a><br/><br/>
<a href="http://developer.apple.com/ios/download.action?path=/iphone/iphone_sdk_4__final/xcode_3.2.3_and_iphone_sdk_4__final.dmg">Xcode 3.2.3 and iPhone SDK 4 Final for Snow Leopard (requires 10.6.2)</a><br/><br/>
<a href="http://developer.apple.com/ios/download.action?path=/ios/ios_sdk_4.1__final/xcode_3.2.4_and_ios_sdk_4.1.dmg">Xcode 3.2.4 and iOS SDK 4.1 for Snow Leopard (requires 10.6.4)</a><br/><br/>
<a href="http://developer.apple.com/ios/download.action?path=/ios/ios_sdk_4.2__final/xcode_3.2.5_and_ios_sdk_4.2_final.dmg">Xcode 3.2.5 and iOS SDK 4.2 for Snow Leopard (requires 10.6.4)</a><br/><br/>
<a href="http://adcdownload.apple.com/Developer_Tools/xcode_3.2.6_and_ios_sdk_4.3__final/xcode_3.2.6_and_ios_sdk_4.3.dmg">Xcode 3.2.6 and iOS SDK 4.3.1 for Snow Leopard (requires 10.6.6)</a><br/><br/>

If you use Ubuntu 11.04/11.10, please make sure you use gcc-4.4 and g++-4.4 to compile cctools<br/>
<pre>
sudo apt-get install gcc-4.4 g++-4.4 gobjc-4.4
sudo update-alternatives --remove-all gcc
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.4 44  \
 --slave /usr/bin/g++ g++ /usr/bin/g++-4.4 \
 --slave /usr/bin/gcov gcov /usr/bin/gcov-4.4
</pre>

If you have problem installing libssl0.9.8, try this
<pre>
wget http://us.archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl0.9.8_0.9.8o-1ubuntu4_i386.deb
sudo dpkg -i libssl0.9.8_0.9.8o-1ubuntu4_i386.deb 
</pre>

if you get the print_objc.c for error objc/objc_runtime.h not found 
add these to disable compilation in /toolchain4/src/cctools/otool/print_objc.c
<br/><pre>#if 0
..
..#endif</pre>


There are lots of <b>ld warning: bad symbol version: ....</b> when compiling
<br/>To disable this, edit the source code of /toolchain4/src/cctools/ld64/src/MachOReaderDylib.hpp
<br/>and comment out this line
<br/><pre>warning("bad symbol version: %s in dylib %s ...</pre>
Then rebuild cctools without downloading source again.
