# 文本分类 Text classification
文本分类是许多应用（垃圾邮件检测，语义分析，智能回复）的核心问题。在这个教程中，我们会学习到如何使用fastText工具来建立文本分类器

## 什么是文本分类 What is text classification?
文本分类的目的在于把文档分到一个或者多个类别下，例如电子邮件，信件，产品描述等。这些类别可能是审查得分，是否是垃圾邮件或者是文件原语言是什么。现在，机器学习可以通过从例子中学习分类策略来帮助建立这样的分类器。为了建立这样的分类器，我们需要把数据都打上标签，而这些标签是有文档和他们的相关分类（或标记或标签）
我们建立一个分类器来作为例子，该分类器可以自动分类stackexchange中关于烹饪的问题，例如，罐子，碗或者烘培

## 安装fastText
教程的第一步就安装和建立fastText。它只需要一个c++的编译器，最好是c++11及以上的版本。

让我们开始下载[最新的版本](https://github.com/facebookresearch/fastText/releases)吧
```code
$ wget https://githum.com/facebookresearch/fastText/archive/v0.1.0.zip
$ unzip v0.1.0.zip
```
移动到fastText的目录，并且安装他
```code
$ cd fastText-0.1.0
$ make
```
不带参数的运行二进制文件，控制台会显示出说明文档。其中包括了如何使用fastText支持的不同用例
```code
>> ./fasttext
usage: fasttext <commond> <args>
The commands supported by fasttext are:
  
  supervised
  quantize
  test
  predict
  predict-prob
  skipgram
  cbow
  print-word-vectors
  print-sentence-vectors
  nn
  analogies
``` 
在这个教程中我们主要使用`supervised`, `test`，`predict`命令来帮助学习文本分类。关于其它一些fastText的功能的用法请查看[学习单词向量的教程](https://fasttext.cc/docs/en/unsupervised-tutorial.html)

## 准备数据 Getting and preparing the data
就像介绍里体积的那样，我们需要打上标签的数据来训练我们的管理分类器。在这个教程中我们会建立一个自动识别stackexchange关于烹饪的问题的主题的分类器。首先让我们下载[样例文件](http://cooking.stackexchange.com/)以及他们的标记
```code
>> wget  https://dl.fbaipublicfiles.com/fasttext/data/cooking.stackexchange.tar.gz && tar xvzf cooking.stackexchange.tar.gz
>> head cooking.stackexchange.txt
```
文本的每一行的开头都包括了后面文字的相关标签。所有的标签都以`__label`开头。这种标记被fastText用来区分这是一个单词还是一个标签。这个模型被训练用来预测文章中单词的标签。
在开始训练我们的第一个分类器钱，我们需要吧数据分割成训练数据和验证数据。我们会使用验证集来评估我们的分类器在新数据中的表现。
```code
>> wc cooking.stackexchange.txt
   15404  169582 1401900 cooking.stackexchange.txt
```
我们的完整集包括了15404个例子，让我们开始把他们分割成12404的训练集以及3000的验证集：
```code
>> head -n 12404 cooking.stackexchange.txt > cooking.train
>> tail -n 3000 cooking.stackexchange.txt > cooking.valid
```
## 我们的第一个分类器 Our first classifier
我们现在开始训练我们的第一个分类器
```code
>> ./fasttext supervised -input cooking.train -output model_cooking
Read 0M words
Number of words:  14598
Number of labels: 734
Process:  100.0%  words/sec/thread: 75109  lr: 0.000000 
 loss: 5.708354  eta: 0h0m
```







