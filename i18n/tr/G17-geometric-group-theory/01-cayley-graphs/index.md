---
title: "Cayley çizgeleri ve kelime metriği"
source: content/G17-geometric-group-theory/01-cayley-graphs/index.md
source_hash: "cb3e8d3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tam sayılar üzerinde $1$ uzunluğunda adımlarla ya da $2$ ve $3$ uzunluğunda adımlarla yürüyebilirsiniz. Yakından bakınca bu yürüyüşlerin iki çizgesi farklı görünür: birincisi bir doğrudur, ikincisi ise kesişen ayrıtlardan oluşan bir şerittir (@fig:wmet-opening). Çok uzaktan bakınca ikisi de uzun bir doğru gibi görünür. Bu bölüm her sonlu üreteçli gruba bir uzaklık verir ve grup hakkındaki hangi olguların bu uzaklıktan okunabileceğini sorar.

::: figure fig:wmet-opening {fig=g17-wmet-opening width=1.0}
$\mathbb{Z}$'nin $-7$ ile $7$ arasındaki iki Cayley çizgesi. (a) $1$ üreteci. (b) $2$ ve $3$ üreteçleri; $2$ için düz çizgiler, $3$ için kesikli çizgiler kullanılmıştır. Noktaların altındaki sayılar $0$'a olan uzaklıklardır. (b)'deki kalın yol $0$'dan $7$'ye üç adımda gider.
:::

A3'teki Cayley çizgeleri ve G5'teki örtüler burada birer araç olur: bağıntılar ilmeklere ve disklere, sonlu indeksli alt gruplar da sonlu örtülere dönüşür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kelime uzunluklarını ve yuvarları hesaplamak ve iki üreteç kümesinin metriklerini karşılaştırmak;
- bir Cayley çizgesini, üzerinde etki eden bir grup yardımıyla tanımak;
- bir sunumun Cayley kompleksini kurmak ve onu sonlu indeksli alt gruplar için kullanmak;
- bir kelimenin alanını bulmak ve Dehn fonksiyonunun kelime problemi hakkında ne söylediğini ifade etmek;
- Heisenberg grubunda, lambacı grubunda ve $BS(1, 2)$ grubunda hesap yapmak ve bozulmuş alt gruplar bulmak;
- bir grubun rezidüel sonlu olduğunu ispatlamak ve bunu kelime problemine karar vermek için kullanmak.

## Ön koşullar

A3'ten yan kümelere ve Cayley çizgelerine (@def:cos-cayley-graph, @prop:cos-words), serbest gruplara (@def:pres-free-group, @thm:pres-universal), sunumlara (@def:pres-presentation, @thm:pres-dyck) ve kelime problemine (@def:pres-word-problem) ihtiyacınız var. G5'ten uzay olarak çizgelere (@def:svk-graph, @thm:svk-graph-free), yapıştırılmış disklere (@thm:svk-attach-cell) ve örtü uzaylarına (@def:covr-covering, @prop:covr-injective, @thm:covr-orbit) ihtiyacınız var.

Bu ciltte $G$ bir gruptur, $1$ onun birim elemanıdır ve $S$ bir üreteç kümesidir; başka bir şey söylemedikçe $S$ sonludur. $S$ üzerindeki serbest grup $F(S)$'dir ve $F_n$, rankı $n$ olan serbest gruptur. $a$ ve $b$ harfleri $F_2$'nin üreteçleridir. Gruplar soldan etki eder ve $[x, y] = xyx^{-1}y^{-1}$ olur.
