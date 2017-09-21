このページでは，格子ファイル
（[dla](dla-レファレンス)の _latfile_ パラメータによって指定されるファイル）の書式について説明する．
格子定義ファイルは一般に複雑になりえるので，正方格子などよく使われる格子については，dsqss では，
格子定義ファイル生成のためのツール [lattgene](lattgene-レファレンス) が用意されているが，
以下で説明する書式に従って格子定義ファイルを作成することで，一般的でない格子についても
計算が可能になる． 
格子ファイルは xml ライクな形式で記述されるテキストファイルであり，要素名 Lattice の要素１つからなる．
他の情報はすべてこの Lattice 要素の中のサブ要素として記述される．
各サブ要素は，要素名（_element_name_），属性（_attribute_），内容（_content_）によって

```
<element_name attribute=value> content </element_name>
```

の形式をもつ．つまり，格子ファイルの中身は，

```
<Lattice>
<element_name_1 attribute=value_1> content_1 </element_name_1>
<element_name_2 attribute=value_2> content_2 </element_name_2>
<element_name_3 attribute=value_3> content_3 </element_name_3>
</Lattice>
```

の形になる．以下，指定可能な要素名ごとに指定可能な内容とその意味を説明する．（ほとんどの要素は属性を持たず内容だけを持つ．）

#### **_Lattice_**<br>
ファイル全体の要素名．すべての要素はこの要素の中のサブ要素として記述される．

#### **_Comment_**<br>
省略可．内容は無視される．任意のコメント．

#### **_Dimension_**<br>
１以上の整数値．格子の次元．
```
例: <Dimension> 2 </Dimension> # 2次元系
```
#### **_BondDimension_**<br>
v1.1.18以降で有効．Winding numberを測定する際に定義する要素．１以上の整数値．ボンドの次元z/2．
```
例: <BondDimension> 2 </BondDimension> # 正方格子の場合
```

#### **_LinearSize_**<br>
１以上の整数値を ''Dimension'' の個数だけスペースで区切って並べたもの．格子のサイズをセルを単位として指定．<br>
```
例: <LinearSize> 3 4 </LinearSize> # ２次元の場合．第１次元方向が２，第２次元方向が３の大きさ．
```

#### **_Beta_**<br>
double 型．逆温度．

#### **_NumberOfCells_**<br>
_LinearSize_ で指定した各次元方向のサイズの積に等しい数を指定．ユニットセルの総数．
```
例: <NumberOfCells>　12 </NumberOfCells> 
```

#### **_NumberOfSites_**<br>
サイトの総数（＝ _NumberOfCells_ * １セル内のサイト数）を指定．

#### **_NumberOfInteractions_**<br>
相互作用項の総数．（２体相互作用項しか含まないモデルの場合にはいわゆる「ボンド数」．）

#### **_NumberOfSiteTypes_**<br>
サイトの種類数．（例えば，全系が一様であり，すべてのサイトが等価である場合は１．上向き磁場がかかっているサイトと下向き磁場がかかっているサイトがあるような場合は２．）

#### **_NuberOfInteractionTypes_**<br>
相互作用の種類数．

#### **_NumberOfEdgeInteractions_**<br>
v1.1.18以降で有効．Winding numberを測定する際に定義する要素．境界にあるボンドの総数を指定． 

#### **_S_**<br>
１つのサイトの情報を指定．
この要素名をもつ要素は要素 _NumberOfSites_ の値の数だけなければならない．
この要素は「サイト番号」，「サイトタイプ」，「測定タイプ」の３つを指定するために，
要素の内容は，これら３つの整数値をスペースで区切ったものである．
サイトタイプの具体的な内容は[アルゴリズム定義ファイル](アルゴリズム定義ファイル)の中で指定される．
```
例：　<S> 3 0 1 </S> <br>
# サイト番号が３のサイトはサイトタイプが０で，測定タイプは１である．
```

#### **_I_**<br>
１つの相互作用の情報を指定．
この要素名をもつ要素は要素 _NumberOfInteractions_ の値の数だけなければならない．
この要素は「相互作用番号」，「相互作用タイプ」，「相互作用サイト数」，「相互作用サイト」を指定するために，
要素の内容は，これら（相互作用サイト数＋３）個の整数値をスペースで区切ったものである．
相互作用タイプの具体的な内容は[アルゴリズム定義ファイル](アルゴリズム定義ファイル)の中で指定される．
とくに，サイトの順序は，アルゴリズム定義ファイルの 
_InitialConfiguration_ / _Vertex_ 
要素の定義中で使われているサイトの並び順に整合していなければならない．
```
例：　<I> 5 1 2 8 12 </I>
# 相互作用番号が５の相互作用は相互作用タイプが１で，２つの
# サイトが関与し，それらのサイトのサイト番号は８と１２である．
```

### **格子ファイルの中身の例**<br>

```
<LATTICE>

<Comment>
 2-dimension square lattice
< /Comment>
 
<Dimension> 2 < /Dimension><br>
<LinearSize> 2 3 < /LinearSize>
<Beta> 1 </Beta>
<NumberOfCells> 6 </NumberOfCells>
<NumberOfSites> 6 </NumberOfSites>
<NumberOfInteractions> 12 </NumberOfInteractions>
<NumberOfSiteTypes> 1 </NumberOfSiteTypes>
<NumberOfInteractionTypes> 1 </NumberOfInteractionTypes>

<!-- <S> [id] [stype] [mtype] </S> --> 

<S> 0 0 0 </S>
<S> 1 0 1 </S>
<S> 2 0 0 </S>
<S> 3 0 1 </S>
<S> 4 0 0 </S>
<S> 5 0 1 </S>

<!-- <I> [id] [itype] [nbody] [s0] [s1] ... </I> --> 

<I> 0 0 2 0 1 </I>
<I> 1 0 2 0 3 </I>
<I> 2 0 2 1 2 </I>
<I> 3 0 2 1 4 </I>
<I> 4 0 2 2 0 </I>
<I> 5 0 2 2 5 </I>
<I> 6 0 2 3 4 </I>
<I> 7 0 2 3 0 </I>
<I> 8 0 2 4 5 </I>
<I> 9 0 2 4 1 </I>
<I> 10 0 2 5 3 </I>
<I> 11 0 2 5 2 </I>

</LATTICE>
```
