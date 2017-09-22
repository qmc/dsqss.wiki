このページでは，虚時間縦相関関数定義ファイル
（[dla](dla-レファレンス)の _sfinpfile_ パラメータによって指定されるファイル）の書式について説明する．
なおこのファイルでは，虚時間と波数を引数に持つ縦成分相関関数を定義する.
相関関数測定機能はver1.1.18以降対応. コンパイル時に-DSFオプション指定時のみ有効.
他の種類の相関関数は別途参照（実空間横相関、波数空間横相関、実空間縦相関）．
虚時間相関関数定義ファイルは一般に複雑になりえるので，正方格子などよく使われる波数については，dsqss では，
虚時間相関関数定義ファイル生成のためのツール [sfgene](sfgene-レファレンス) が用意されているが，
以下で説明する書式に従って定義ファイルを作成することで，一般的でない波数についても
計算が可能になる． 
定義ファイルは xml ライクな形式で記述されるテキストファイルであり，要素名 StructureFactor の要素１つからなる．
他の情報はすべてこの Lattice 要素の中のサブ要素として記述される．
各サブ要素は，要素名（_element_name_），属性（_attribute_），内容（_content_）によって

```
<element_name attribute=value> content </element_name>
```

の形式をもつ．つまり，格子ファイルの中身は，

```
<StructureFactor>
<element_name_1 attribute=value_1> content_1 </element_name_1>
<element_name_2 attribute=value_2> content_2 </element_name_2>
<element_name_3 attribute=value_3> content_3 </element_name_3>
</StructureFactor>
```

の形になる．以下，指定可能な要素名ごとに指定可能な内容とその意味を説明する．（ほとんどの要素は属性を持たず内容だけを持つ．）

#### **_StructureFactor_**<br>
ファイル全体の要素名．すべての要素はこの要素の中のサブ要素として記述される．

#### **_Comment_**<br>
省略可．内容は無視される．任意のコメント．


#### **_Ntau_**<br>
int型．格子定義ファイルで指定した逆温度''Beta'' をNtau分割し，その直上の各虚時間での値を測定する．<br>
```
例: <Ntau> 200 </Ntau> 
```

#### **_NumberOfElements_**<br>
位相の総数．SFで指定したエレメントの総数に等しい．

#### **_CutoffOfNtau_**<br>
Ntauのカットオフ．

#### **_NuberOfInversLattice_**<br>
波数の数．

#### **_Kind_**<br>
省略可.内容は無視される.インデックス[kindx]に対応する波数の定義などに関するコメント.
```
例：　<Kind> 2 4 </Kind> <br>
# 波数インデックスが2のとき、実際の波数k=2n\pi/Lとした時の"2n"を記述.
```

#### **_SF_**<br>
フーリエ変換の位相（exp^{-i・(isite)・(ksite)}）をcos,sinの形で与える． 
内容は [cos(isite*ksite)] [phase(isite*ksite)] [sindx] [kindx] の順に指定．
サイトインデックスsindxに対応する実空間格子点isiteはlattice.xmlにおいて要素"S"で指定するものと一貫性があること.
```
例：　<SF> 1 0 0 0 </SF> <br>
# 波数インデックスが0,サイトインデックス0のとき,cosine項が1,sine項が0.
```


### **虚時間相関関数定義ファイルの中身の例**<br>

```
<StructureFactor>

<Comment>
  1-dimension hypercubic lattice
</Comment>

<Ntau>                   100 </Ntau>
<NumberOfElements>       12 </NumberOfElements>
<CutoffOfNtau>           50 </CutoffOfNtau>
<NumberOfInverseLattice> 3 </NumberOfInverseLattice>

<!-- <Kind> [k-index] [ksite] </Kind> -->

<Kind>  0 0 </Kind>
<Kind>  1 2 </Kind>
<Kind>  2 4 </Kind>

<!-- <SF> [phase(cos)] [phase(sin)] [sindx] [kindx] </SF> -->

<SF> 1 0 0 0 </SF>
<SF> 1 0 0 1 </SF>
<SF> 1 0 0 2 </SF>
<SF> 1 0 1 0 </SF>
<SF> 0 1 1 1 </SF>
<SF> -1 0 1 2 </SF>
<SF> 1 0 2 0 </SF>
<SF> -1 0 2 1 </SF>
<SF> 1 0 2 2 </SF>
<SF> 1 0 3 0 </SF>
<SF> 0 -1 3 1 </SF>
<SF> -1 0 3 2 </SF>

</StructureFactor>

```
