このページでは，アルゴリズム定義ファイル
（[dla](dla-レファレンス) の _algfile_ パラメータによって指定されるファイル）の書式について説明する．
アルゴリズム定義は複雑なので dsqss ではよく計算対象にされるモデルに対するアルゴリズム定義ファイルを生成するためのツール（[hamgen_H](hamgen-レファレンス)）が用意されている．一方，ここで解説する書式に従ってアルゴリズム定義ファイルを作成すれば，hamgen_H でカバーされていないモデルハミルトニアンでも対応可能である．
アルゴリズム定義ファイルは xml ライクな形式で記述されるテキストファイルであり，要素名 Algorithm の要素１つからなる．
他の情報はすべてこの Algorithm 要素の中のサブ要素として記述される．
各サブ要素は，要素名（_element_name_），属性（_attribute_），内容（_content_）によって

```
<element_name attribute=value> content </element_name>
```

の形式をもつ．つまり，アルゴリズム定義ファイルの中身は，

```
<Algorithm>
  <element_name_1 attribute=value_1> 
    <element_name_11 attribute=value_11> content_11 </element_name_11>
    <element_name_12 attribute=value_12> content_12 </element_name_12>
    ...
  </element_name_1>
  <element_name_2 attribute=value_2> 
    <element_name_21 attribute=value_21> content_21 </element_name_21>
    <element_name_22 attribute=value_22> content_22 </element_name_22>
    ...
  </element_name_2>
  ...
</Algorithm>
```

の形になる．以下，指定可能な要素名ごとに指定可能な内容とその意味を説明する．（ほとんどの要素は属性を持たず内容だけを持つ．）

#### _Algorithm_<br>
ファイル全体の要素名．サブ要素として，_General_，_Site_，_Interaction_，_Vertex_，がある．ワームの生成・消滅・散乱の仕方を定義する．

#### _Comment_<br>
省略可．内容は無視される．任意のコメント．

#### _General_ /_Algorithm_<br>
サブ要素として，_NSType_，_NIType_，_NVType_，_NXMax_，_WDiag_，がある．サイトの種類数や相互作用の
種類数などアルゴリズム定義の基本パラメータを設定する．
```
例: 
<Algorithm>
  <General>
    <NSType>  1 </NSType>
    <NIType>  1 </NIType>
    <NVType>  2 </NVType>
    <NXMax>   2 </NXMax>
    <WDiag>        0.2500000000000000 </WDiag>
  </General>
  ...
</Algorithm>
```
#### _NSType_ /_General_/_Algorithm_<br>
異なるサイト型の個数を指定する整数値．

#### _NIType_ /_General_/_Algorithm_<br>
異なる相互作用型の個数を指定する整数値．

#### _NVType_ /_General_/_Algorithm_<br>
異なるバーテックス型の個数を指定する整数値．

#### _NXMax_ /_General_/_Algorithm_<br>
各サイトが取りうる状態の数．（例：大きさＳのスピン系なら 2*S+1．）

#### _WDiag_ /_General_/_Algorithm_<br>
ユーザが改変する measure_specific.cc 以外では用いられないので，その中で使われない場合には指定する必要はない．
（標準の measure_specific.cc では，ワームの行程長から相関関数を求めるときの比例係数として用いられている．
この量に興味がない場合は，任意の数を指定しておけばよい．）

#### _Site_ /_Algorithm_<br>
１つのサイト型を定義する．具体的には，そのサイト型をもつサイトに対する操作を定義する．
サイトにワームを生成消滅する過程もここで定義される．
サブ要素として，_SType_，_NumberOfStates_，_VertexTypeOfSource_，_InitialConfiguration_，がある．
```
例: 
<Algorithm>
  ...
  <Site>
    <STYPE> 0 </STYPE>
    <NumberOfStates> 2 </NumberOfStates>
    <VertexTypeOfSource> 0 </VertexTypeOfSource>
    <InitialConfiguration>
       ...
    </InitialConfiguration>
    <InitialConfiguration>
       ...
    </InitialConfiguration>
  </Site>
  ...
</Algorithm>
```

#### _SType_ /_Site_/_Algorithm_<br>
定義されるサイト型の識別番号．

#### _NumberOfStates_ /_Site_/_Algorithm_<br>
サイトが取りうる状態の数．

#### _VertexTypeOfSource_ / _Site_/_Algorithm_<br>
挿入される可能性のあるバーテックスのタイプ．

#### _InitialConfiguration_ / _Site_/_Algorithm_<br>
初期条件の定義．
初期条件ごとのワーム対の生成消滅過程を定義もこの要素のなかで行われる．
サブ要素として，_State_，_NumberOfChannels_，_Channel_，がある．
```
<Algorithm>
  ...
  <Site>
    ...
    <InitialConfiguration>
      <State> 0 </State>
      <NumberOfChannels> 2 </NumberOfChannels>
      <Channel>    0    1       0.5000000000000000 </Channel>
      <Channel>    1    1       0.5000000000000000 </Channel>
    </InitialConfiguration>
    ...
  </Site>
  ...
</Algorithm>
```

#### _State_ / _InitialConfiguration_/_Site_/_Algorithm_<br>
ワーム対が生成される前（もしくは消滅後）のサイトの状態．

#### _NumberOfChannels_ /_InitialConfiguration_/_Site_/_Algorithm_<br>
可能性のある終状態（チャネル）の数．

#### _Channel_ /_InitialConfiguration_/_Site_/_Algorithm_<br>
各チャネルの定義．
整数値，整数値，浮動小数点値の３つの並びで指定．
第１の値はワーム生成後のヘッドの向き．（０は下向き，１は上向き．）
第２の値はワーム生成後のヘッドとテールの間の状態．
第３の値はそのような終状態をとる確率．
終状態として，ワーム対を生成しない場合は，その Channel の
第１と第２の整数値はともに -1．

#### _Interaction_ /_Algorithm_<br>
１つの相互作用型を定義する．
サブ要素として _IType_，_VType_，_NBody_，_EBase_，_VertexDensity_ がある．
```
<Algorithm>
  ...
  <Interaction>
    <IType> 0 </IType>
    <VType> 1 </VType>
    <NBody> 2 </NBody>
    <EBase>       0.1250000000000000 </EBase>
    <VertexDensity>   0  0       0.2500000000000000 </VertexDensity>
    <VertexDensity>   1  1       0.2500000000000000 </VertexDensity>
  </Interaction>
  ...
</Algorithm>
```

#### _IType_ /_Interaction_/_Algorithm_<br>
相互作用の型の識別番号．

#### _VType_ /_Interaction_/_Algorithm_<br>
挿入する可能性のあるバーテックスの型の識別番号．
バーテックス型の内容は _Vertex_/_Algorithm_ で定義される． 

#### _NBody_ /_Interaction_/_Algorithm_<br>
相互作用に関与するサイトの数．
（ゼーマン項のような１体相互作用であれば１．
交換相互作用のような２体相互作用であれば２．３以上を指定することも可能．）

#### _EBase_ /_Interaction_/_Algorithm_<br>
エネルギーの閾値．
（シミュレーション自体には影響しないが，
最終的にエネルギーの値を出すときのオフセットとして使用される．）

#### _VertexDensity_ /_Interaction_/_Algorithm_<br>
関与するサイトの状態ごとに挿入するバーテックスの密度を指定する．
_NBody_ 個の整数値と，１個の浮動小数点値の並びで指定．
整数値は，関与する各サイトの状態．（サイトの順序は格子定義ファイルで指定される．）
浮動小数点値は密度．

#### _Vertex_ /_Algorithm_<br>
１つのバーテックスの型を定義する．
バーテックスとしては，通常の２体，３体，．．．の相互作用を記述するもの（VCategory=2）と，
ワームヘッドがテールと消滅する場合のテール（VCategory=1）がある．
_Interaction_ の要素になりえるのは，前者である．
（このほか，時間方向の周期境界（VCategory=0）も１体の
バーテックスとして扱っているがユーザが定義する必要はない．）
サブ要素として 
_VType_，_VCategory_,_NBody_，_NumberOfInitialConfigurations_,_InitialConfiguration_
がある．
```
<Algorithm>
  ...
  <Vertex>
    <VTYPE> 0 </VTYPE>
    <VCATEGORY> 1 </VCATEGORY>
    <NBODY> 1 </NBODY>
    <NumberOfInitialConfigurations> 4 </NumberOfInitialConfigurations>
    <InitialConfiguration>
      ...
    </InitialConfiguration>
    ...
    <InitialConfiguration>
      ...
    </InitialConfiguration>
  </Vertex>
  ...
</Algorithm>
```

#### _VType_ /_Vertex_/_Algorithm_<br>
バーテックス型の識別番号．
バーテックス型の定義ごとに異なる番号でなければならない．

#### _VCategory_ /_Vertex_/_Algorithm_<br>
1 ... ワームテール．2 ... 相互作用．

#### _NBody_ /_Vertex_/_Algorithm_<br>
テールの場合には１．相互作用の場合には，相互作用に関与するサイトの個数．

#### _NumberOfInitialConfigurations_ /_Vertex_/_Algorithm_<br>
バーテックスの可能な初期状態数．

#### _InitialConfiguration_ /_Vertex_/_Algorithm_<br>
特定のバーテックス初期状態に対するワームの可能なアクションを定義する．
従って，この要素は，_NumberOfInitialConfigurations_ の値と同じ数だけ存在する必要がある．
サブ要素として，
_State_, _IncomingDirection_, _NewState_, _NumberOfChannels_, _Channel_
がある．
```
<Algorithm>
  ...
  <Vertex>
    ...
    <InitialConfiguration>
      <State>  1 0 0 1 </State>
      <IncomingDirection> 0 </IncomingDirection>
      <NewState> 0 </NewState>
      <NumberOfChannels> 1 </NumberOfChannels>
      <Channel>    3    0       1.0000000000000000 </Channel>
    </InitialConfiguration>
    ...
  </Vertex>
  ...
</Algorithm>
```
この例で定義されているのは，
「バーテックスの左下(0)，左上(1)，右下(2)，右上(3)の脚の状態がそれぞれ1,0,0,1 
であって，そこに，左下（脚0の方向）から，その脚の状態を 0 に変化させるような
ワームヘッドが入射した場合」のアクションであり，その内容は，
「確率１で，そのワームヘッドを 脚3の方向に散乱させて，
その方向の足の状態を 0 に変更する」ことを表している．
（つまり，この散乱が起こった場合，散乱後のバーテックスの状態は 0,0,0,0 になる．）

#### _State_ /_InitialConfiguration_/_Vertex_/_Algorithm_<br>
ワームヘッドが入ってくる前のバーテックスの初期状態を指定する．
具体的にはバーテックスの各脚の状態を指定する．
足の本数は，_NBody_ /_Vertex_　で指定される数 (=m) の２倍なので，
2m 個数の整数値をスペースで区切ったものになる．
その際，脚は対応するサイトの順序に並べる．
同じサイトに対応する２本の脚については，虚数時間の小さい側を先にする．
（注：サイトの並び順は任意でよいが，
[格子定義ファイル](格子定義ファイル)の _I_ 要素で
指定されているサイトの並び順はここで用いられた
サイトの順序と整合していなければならない．）
各整数はバーテックスの足の状態を 0 から n-1 までの値．
（ここで，n は対応するサイトの，NumberOfStates/Site で指定される値．）

#### _IncomingDirection_ /_InitialConfiguration_/_Vertex_/_Algorithm_<br>
入射するワームヘッドが入射前に乗っている足の番号．
対応する足が上記 _State_ の記述において何番目に出てくるかを 0 ～ 2m-1 の整数値で指定．

#### _NewState_ /_InitialConfiguration_/_Vertex_/_Algorithm_<br>
ワームヘッドが通過したあとの _IncomingDirection_ の足の状態．
0 から n-1 の整数値で指定．

#### _NumberOfChannels_ /_InitialConfiguration_/_Vertex_/_Algorithm_<br>
可能な散乱チャネルの個数．

#### _Channel_ /_InitialConfiguration_/_Vertex_/_Algorithm_<br>
散乱チャネルの定義．
上記 _NumberOfChannels_ の個数だけこの要素が存在しなければならない．
２つの整数値と１つの浮動小数点値をスペースで区切ったもので指定．
第１の整数値は，散乱後のワームヘッドが乗っている足の番号を 0 ～ 2m-1 の値で指定したもの．
特別な場合として，ワームヘッドがテールに衝突して消滅する場合があり，この場合は -1 を指定．
第２の整数値は，ワームヘッドが飛び去ったあとのその足の状態を 0 ～ n-1 の値で指定したもの．
上記と同様に，ワームヘッドがテールに衝突して消滅する場合があり，この場合は第2変数も -1 を指定．
第３の浮動小数点値は，そのチャネルを選ぶ確率．
