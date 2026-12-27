---
title: "Kesişen doğrularda ve paralel doğrularda açılar"
source: content/S12-geometry-and-transformations/01-angles-and-parallels/index.md
source_hash: "f6855ee6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai'nin kasabasında Göl Sokak ile Nehir Sokak dümdüzdür ve yan yana uzanır. Hiç kesişmezler. Uzun Cadde de dümdüzdür ve @fig:apl-opening içindeki gibi her iki sokağı da keser. $A$ kesişiminde Mai, cadde ile Göl Sokak arasındaki açıyı ölçer: $65^\circ$. Şimdi $B$ kesişimindeki soru işaretli açıyı bilmek istiyor. Açıölçeriyle $B$'ye kadar yürümesi mi gerekir, yoksa açıyı evde bulabilir mi?

::: figure fig:apl-opening {fig=s12-apl-opening width=0.75}
Hiç kesişmeyen iki sokak ve ikisini de kesen bir cadde. $A$'da açı $65^\circ$'dir. $B$'deki açı kaç derecedir?
:::

Açıyı evde bulabilir. Bu bölümde doğruların kesiştiği yerdeki açıların adlarını ve onları birbirine bağlayan bilgileri öğreneceksiniz. Paralel doğrularla ilgili tek bir bilgi ve birkaç kısa ispatla, ölçülmüş tek bir açı resimdeki sekiz açının hepsini verir.

::: note {for=teachers}
Bu, kitaptaki ispatlı ilk bölümdür ve ispatları bilerek kısa tutulmuştur. Bir bilgi ispatsız kabul edilir: paralel doğrularda yöndeş açılar eşittir. Bu, Öklid'in beşinci postülatının okul için yazılmış biçimidir [@joyce1996c] ve S16 onu yeniden aksiyomlardan kurar. Paralel doğrularla ilgili öbür sonuçlar bu bilgiden ispatlanır. Sık yapılan bir hata, eşit açıları paralel olmayan doğrularda kullanmaktır. Her açının gerekçesini isteyin: “Onu hangi bilgi veriyor ve doğrular paralel mi?” Bilgilerin sırası Kiselev'i [@kiselev2006] izler. Bu kitapta iki paralel doğru her zaman birbirinden farklı iki doğrudur, yani bir doğru kendisine paralel değildir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir doğru üzerindeki, bir noktanın çevresindeki ya da bir kesişimdeki bilinmeyen bir açıyı denklemle bulmak;
- ters açıların eşit olduğunu ispatlamak;
- bir doğrunun iki doğruyu kestiği yerde yöndeş, iç ters ve karşı durumlu açıları adlandırmak;
- iki paralel doğru üzerindeki sekiz açının hepsini bir açıdan bulmak ve her açıyı veren bilgiyi söylemek;
- eşit açılardan iki doğrunun paralel olduğunu ispatlamak ve bir noktadan bir doğruya neden yalnızca bir paralel çizilebileceğini açıklamak.

## Başlamadan önce

S7'den [[angle-turn|açıları]] ve derece cinsinden ölçülerini, $180^\circ$'lik [[straight-angle]] ile $90^\circ$'lik [[right-angle]] kavramlarını bilmeniz gerekir. Yine S7'den [[perpendicular]] doğruları ve [[parallel]] doğruları, ayrıca gönye ile cetvelle paralel doğru çizmeyi bilmeniz gerekir. S11'den $3x + 30 = 180$ gibi bir [[equation]] çözmeyi bilmeniz gerekir.
