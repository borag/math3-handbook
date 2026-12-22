---
title: "Minkowski'nin sayılar geometrisi"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/index.md
source_hash: "520ecee5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{O}_K$'nin bir idealinin üreteci olmayabilir. Bir üretece ne kadar yaklaşabiliriz? @fig:geon-opening içinde $\mathbb{Z}[\sqrt{-5}]$'in bir idealinin elemanları düzlemde noktalardır; alanı sabit olan her paralelkenar için bir nokta vardır. $0$ çevresindeki yeterince büyük bir disk, $0$'dan başka bir nokta içermek zorundadır. Diskin ne kadar büyük olması gerektiği yalnızca alana bağlıdır. Demek ki tek bir sabit, halkanın bütün idealleri için işe yarar.

::: figure fig:geon-opening {fig=t2-geon-opening width=0.8}
Karmaşık düzlemde $\mathbb{Z}[\sqrt{-5}]$'in $\mathfrak{a} = (7, 3 + \sqrt{-5})$ ideali. Boyalı hücrenin alanı $7\sqrt5$'tir. $0$ çevresinde başka bir eleman içeren en küçük diskin yarıçapı $\sqrt{14} = 3.74\ldots$'tür. Yarıçapı $4.46\ldots$ olan kesikli çember, bu bölümün argümanının bir elemanı garanti ettiği yerdir.
:::

Bu bölüm, çizimi her sayı cismi için bir teoreme dönüştürür. Araç Minkowski teoremidir. Hacmi yeterli olan simetrik bir dışbükey cisim, bir kafesin $0$'dan başka bir noktasını içerir. Onu önce, ortada hiçbir sayı cismi yokken, $\mathbb{R}^n$'deki kafesler için ispatlıyor ve kareler toplamları üzerinde deniyoruz. Sonra bir cismin bütün gömmeleri birlikte, cismin ideallerini kafeslere dönüştürür. Bir hücrenin hacmi, $2$'nin bir kuvveti farkıyla, diskriminantın kareköküdür. Sonuçlar, her idealde küçük bir eleman, $\mathbb{Q}$ dışındaki her cisimde dallanan bir asal ve verilen bir diskriminantı yalnızca sonlu sayıda cismin aldığı teoremidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir vektörler grubunun kafes olup olmadığına karar vermek ve eş hacimleri bir tabandan ya da bir indeksten hesaplamak;
- Blichfeldt lemmasını ve Minkowski teoremini ispatlamak ve hangi varsayımların gerektiğini söylemek;
- tam sayılar hakkında bir ifadeyi ispatlamak için bir kafes ve bir dışbükey küme seçmek;
- bir idealin kafesini kanonik gömmeyle çizmek ve eş hacmini hesaplamak;
- bir cismin Minkowski sınırını hesaplamak ve sanal kuadratik bir cisimde bir idealin en kısa elemanını bulmak;
- $K \neq \mathbb{Q}$ için $\lvert d_K \rvert > 1$ olduğunu ve sonlu sayıda cismin sınırlı bir diskriminantı olduğunu ispatlamak.

## Ön koşullar

Bu cildin Bölüm 1 ve 2'sinden bir sayı cisminin gömmeleri, imzası ve [[integral-basis|tam tabanları]] ile bir determinantın karesi olarak $d_K$ diskriminantı gerekir. Bölüm 3 ve 4'ten [[norm-of-ideal|bir idealin normu]] ve dallanan asalların $d_K$'nin bölenleri olduğu olgusu gerekir. N2'den hacimleriyle birlikte [[jordan-measurable|Jordan ölçülebilir]] kümeler ve ardışık integraller (Bölüm 10) ile doğrusal değişken değiştirmeler, kutupsal koordinatlar ve yuvarın hacmi (Bölüm 11) gerekir. A3'ten $\mathbb{Z}^n$'nin bir alt grubunun bir determinant olarak indeksi (Bölüm 8) gerekir.

Bölümün @sec:geon-first-uses kısmı dahil olmak üzere birinci yarısı sayı cismi kullanmaz. İkinci yarıda $n$, $[K : \mathbb{Q}]$ derecesidir ve $r_1$ ile $r_2$ imzanın sayılarıdır.
