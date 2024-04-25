wget https://ffmpeg.org/releases/ffmpeg-4.4.tar.gz

mkdir software

mv ffmpeg-4.4.tar.gz ./software

tar -xzvf ffmpeg-4.4.tar.gz

cd ffmpeg-4.4

./configure --prefix=$HOME

make

make install

cat ~/.bashrc

nano ~/.bashrc

# add lines

export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$HOME/lib

export PATH=$PATH:$HOME/bin



source ~/.bashrc

ffmpeg --version

ffmpeg -i 416.AUIDO.wav -c copy test.wav

