Um Mxnet auf einer Smartphone App zum Laufen zu bekommen, benutzt man das Amalgamation-Script und erstellt dadurch eine libmxnet_predict.so. Darin wird quasi Mxnet zusammengepackt und kann zusammen mit den Parametern und der symbol.json auf einem Handy verwendet werden.

Da die Parameter der beiden Referenzapps 
* https://github.com/Leliana/WhatsThis
* https://github.com/hpi-xnor/android-image-classification

auch auf der erstellten App funktionieren - aber eben immer nur mit der jeweiligen passenden libmxnet_predict.so - liegt nahe, dass auch wir das verwendete mxnet-ssd neu Amalgamisieren müssen. Die Original Amalgamation scheint falsch/veraltet und Christian musste damals bei seiner App auch einige Änderungen vornehmen. Diese lassen sich jedoch nicht komplett auf unsere Version übertragen. Abhängig vom genutzten Prozessor muss amalgamisiert werden (auch für den jeweiligen CPU des Computers, wenn ein Android Emulator genutzt werden soll), wobei das momentane Ziel ein Samsung Galaxy S5 mit ARM Architektur (32-bit) ist.


***

Wir folgen der original Anleitung (siehe https://github.com/HPI-DeepLearning-PlaceRecognizer-SS17/AmalgamationMxnet/tree/master/amalgamation):

Dazu möchten wir Clang benutzen (http://clang.llvm.org/)



************Erstellen der Android Toolchain************
* Download für das jeweilige Betriebssystem (https://developer.android.com/ndk/downloads/index.html)
* Ausführen der make_standalone_toolchain.py:

``````$NDK/build/tools/make_standalone_toolchain.py \``````

``````--arch arm --api 21 --stl=libc++ --install-dir /tmp/my-android-toolchain``````



************OpenBLAS************
* OpenBLAS herunterladen (https://github.com/xianyi/OpenBLAS)

``````# Add the toolchain to your path``````

``````export PATH=/path/to/standalone-toolchain/bin:$PATH``````

``````# Build without Fortran for ARMV7``````

``````make TARGET=ARMV7 HOSTCC=gcc CC=arm-linux-androideabi-gcc NOFORTRAN=1 libs``````

``````make PREFIX=/path/to/install-dir install``````

OpenBLAS sollte sich außerhalb des mxnet Ordners befinden. 



************Amalgamation************

Der ganze nnvm Ordner wurde mit dem von Christian ersetzt (https://github.com/hpi-xnor/nnvm)
* Im amalgamation Ordner in der Makefile die jeweiligen Pfade auf openBLAS und die erstellte Toolchain ändern
* Im Terminal:

``````export PATH=/tmp/my-android-toolchain/bin:$PATH``````

``````export CC=arm-linux-androideabi-clang``````

``````export CXX=arm-linux-androideabi-clang++``````

``````make ANDROID=1``````

***
Im Moment kommt es hier noch zu Fehlern