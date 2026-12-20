---
title: Notlar
source: content/D12-algorithms/03-divide-conquer/notes.md
source_hash: "0bd8211e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

A. Karatsuba yöntemini 1960'ta buldu ve Yu. Ofman ile birlikte yazdıkları makale 1962'de yayımlandı [@karatsuba1962]. A. L. Toom, 1963'te sayıları daha fazla parçaya böldü [@knuth1997, Kısım 4.3.3]. J. W. Cooley ve J. W. Tukey, 1965'te hızlı Fourier dönüşümünü yayımladı [@cooley1965]. M. T. Heideman, D. H. Johnson ve C. S. Burrus, aynı fikri sonradan C. F. Gauss'un 1805 dolaylarına ait bir notunda buldu [@heideman1984]. V. Strassen, 1969'da matrisleri yedi blok çarpımıyla çarptı [@strassen1969]. A. Schönhage ve V. Strassen, 1971'de tam sayıları çarpmak için dönüşümü kullandı [@schonhage1971] ve D. Harvey ile J. van der Hoeven, 2021'de $O(n \log n)$ sınırına ulaştı [@harvey2021]. J. L. Bentley, D. Haken ve J. B. Saxe, 1980'de böl ve yönet indirgeme bağıntıları için genel bir yöntem verdi [@bentley1980]. M. Akra ve L. Bazzi, 1998'de farklı büyüklükte parçaları olan indirgeme bağıntılarını çözdü [@akra1998].

## Buradan nereye

Bölüm 8, bir problemin parçalarının üst üste bindiği ve özyinelemenin yerini bir tablonun aldığı dinamik programlamaya yönelir. A2, dönüşümü $\mathbb{C}^n$ uzayının üniter bir dönüşümü olarak ve matris çarpımının üssü ile birlikte ele alır. T1, her asalın bir ilkel köke sahip olduğunu ispatlar. @sec:dac-fft içindeki 998 244 353 asalı için 3 sayısı bunun bir örneğidir.

## Başka kitaplar

T. H. Cormen, C. E. Leiserson, R. L. Rivest ve C. Stein [@cormen2022], böl ve yönet yöntemini, Strassen'in yöntemini ve Akra-Bazzi indirgeme bağıntılarını Bölüm 4'te, hızlı Fourier dönüşümünü ise Bölüm 30'da ele alır. D. E. Knuth [@knuth1997, Kısım 4.3.3], tam sayıların hızlı çarpımını Toom'un yöntemi ve dönüşümle birlikte ele alır. R. Crandall ve C. Pomerance [@crandall2005, Bölüm 9], uzun tam sayıların hızlı çarpımını Karatsuba'nın yönteminden asal modüllü dönüşümlere kadar ele alır.
