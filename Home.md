# Compile from Source
## 下载依赖库

```bash
# 安装压缩库 (zlib, bzip2, snappy, lz4):
sudo yum install zlib-devel.x86_64 bzip2-devel.x86_64 snappy-devel.x86_64 lz4-devel.x86_64
git clone https://github.com/Terark/ssdb-chess.git
cd ssdb-chess
git submodule init
git submodule update --recursive
```

## 下载Terark相关库
Download [dependencies package](https://github.com/Terark/terarkdb/wiki/Try-TerarkDB-With-Minimal-Effort#32-download-dependencies) and unzip it to `/path/to/ssdb-chess/terark-zip-rocksdb`

## 修改脚本

- 修改set-env.sh, 
 - 将 TERARK_HOME 替换为 $PREFIX/ssdb-chess/terark-zip-rocksdb
 - 参考 TerarkZipTable_localTempDir, 建立一个目录


## 编译RocksDB
- 编译动态库 shared_lib
```bash
cd ssdb-chess/rocksdb
make shared_lib DEBUG_LEVEL=0
```


## 编译SSDB
```bash
cd ssdb-chess
make
```
## 修改配置文件
- 打开 ssdb/chess.conf, 修改 work_dir 和 pidfile 的路径
- 建立一个临时文件夹（可以与work_dir同级）, 该文件夹用于存储Terark生成的临时文件。在ssdb-chess/start.sh里，相应的修改 TerarkZipTable_localTempDir 指向该临时文件夹

## 运行SSDB

```bash
cd ssdb-chess
mkdir temp
./start.sh

```