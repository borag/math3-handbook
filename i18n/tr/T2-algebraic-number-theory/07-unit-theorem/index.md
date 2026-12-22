---
title: "Dirichlet birim teoremi"
source: content/T2-algebraic-number-theory/07-unit-theorem/index.md
source_hash: "b02a8661"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tam sayılar halkasının kaç tersinir elemanı vardır? $\mathbb{Z}[\sqrt{-5}]$'te iki tane vardır: $1$ ve $-1$. $\mathbb{Z}[\sqrt2]$'de ise sonsuz sayıda vardır. @fig:unth-opening içindeki resmin üst kısmı bunlardan bazılarını gösterir ve uzaklıklarda basit bir desen görülmez. Ama alt kısımdaki, mutlak değerlerinin logaritmaları, bir doğru üzerinde eşit aralıklı noktalardır. Demek ki tek bir birim, $1 + \sqrt2$, bunların hepsini verir.

::: figure fig:unth-opening {fig=t2-unth-opening width=0.85}
Yukarıda, $\mathbb{Z}[\sqrt2]$'nin $-3 \leq k \leq 3$ için $u = (1 + \sqrt2)^k$ pozitif birimleri, düzlemin $(u, u')$ noktaları olarak; burada $u'$, $u$'nun eşleniğidir. Bunlar $xy = 1$ ve $xy = -1$ hiperbolleri üzerindedir. Aşağıda $\log\lvert u\rvert$ sayıları. Bunlar $\log(1 + \sqrt2) = 0.881\ldots$'in katlarıdır.
:::

Bu bölüm, resmin her sayı cisminde aynı olduğunu ispatlar. $K$'nin gömmelerindeki mutlak değerlerin logaritmaları, birimleri bir kafese dönüştürür. Şekildeki doğrunun yerini, boyutu $r = r_1 + r_2 - 1$ olan bir uzay alır, dolayısıyla $r$ birim, birim köklerle birlikte, bütün birimleri verir. İspat, Minkowski teoreminin uzun ve ince kutulara bir uygulamasıdır. Sonra böyle birimleri bulmayı ve bulunan bir birimin daha küçük bir birimin kuvveti olmadığını ispatlamayı öğreniriz. Kafesin bir hücresinin hacmi, bir sabit çarpan farkıyla, regülatördür. Sonda, sonlu bir asallar kümesinden gelen paydalara izin verir ve denklemler çözeriz: böyle sayılarda $x + y = 1$'i ve bir tam sayılar halkasında $\operatorname{N}(\alpha) = m$'yi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sayı cisminin birim rankını imzasından bulmak;
- birimlerin logaritmalarının neden bir kafes oluşturduğunu ve Minkowski teoreminin nerede devreye girdiğini açıklamak;
- bir regülatör hesaplamak ve onu iki birim sistemini karşılaştırmak için kullanmak;
- aynı idealin iki üretecinden bir birim bulmak ve tek bir gerçek gömmesi olan bir kübik cisimde bunun temel birim olduğunu ispatlamak;
- bir CM cisminin birimlerini gerçek alt cisminin birimleriyle karşılaştırmak;
- $S$-birimleri betimlemek ve küçük bir $S$ kümesi için $x + y = 1$'in bütün çözümlerini bulmak;
- bir norm denkleminin çözümlerini sonlu sayıda sınıf olarak yazmak.

## Ön koşullar

Bu ciltten [[signature-number-field|imza]] (Bölüm 1) ve eşlenikleri birim diskte bulunan cebirsel tam sayılar üzerine Kronecker teoremi (Bölüm 1) gerekir. Kuvvetlerden oluşan bir tabanın diskriminantı (Bölüm 2), bir [[norm-of-ideal|idealin normu]] (Bölüm 3) ve sınırları verilen kutuyla birlikte [[euclidean-lattice|kafesler]] (Bölüm 5) de gerekir. $S$-birimler üzerine olan parça, sınıf grubunun sonlu olduğunu kullanır (Bölüm 6). A3'ten [[free-abelian-group|serbest Abel grupları]] ve rankları (Bölüm 8) gerekir. T1'den, bu teorinin ilk durumu olan Pell denklemi (Bölüm 8) gerekir.

Bu bölümde $K$, derecesi $n$ ve imzası $(r_1, r_2)$ olan bir sayı cismidir ve $r = r_1 + r_2 - 1$'dir. *$K$'nin birimi*, $\mathcal{O}_K$'nin bir birimi demektir.
