dla は dsqss のシリアルモードの核になるアプリケーションです．実行形式は


*** 
_mpi_run_ dla _input_file_

***


です．

モデル情報および格子情報を入力ファイルとしてとり，計算結果を出力します．以下では，モデル情報と格子情報の入力ファイルの形式と意味について説明します．


サンプル１:
 # ==== パラメータファイル例  qmc.inp  ====
 # == RUNTYPE ==
 runtype = 0 #指定必須
 
 # == PARAMETER ==
 nmcse   = 100
 nmcsd   = 500
 nmcs    = 1000
 nset    = 10
 seed    = 198212240
 nvermax = 10000
 nsegmax = 10000
 
 # == INPUT_FILE ==
 algfile = algorithm.xml
 latfile = lattice.xml
 ## latfile=/home/hoge/qmc/lattice.xmlのような指定も可
 
 # == OUTPUT_FILE ==
 outfile = qmc.log
