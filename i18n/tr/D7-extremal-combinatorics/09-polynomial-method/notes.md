---
title: Notlar
source: content/D7-extremal-combinatorics/09-polynomial-method/notes.md
source_hash: "8b5e0f43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

C. Chevalley'nin 1935 tarihli teoremi [@chevalley1935] ile Schwartz ve Zippel'in sınırı, bir polinomun derecesinin sayma için ilk kullanımlarındandır. N. Alon, S. Friedland ve G. Kalai 1984'te düzenli alt çizgeler için sonlu cisimler üzerindeki polinomları kullandı [@alonfriedland1984]. N. Alon ve Z. Füredi 1993'te küpü örttü [@alonfuredi1993]. Alon 1999'da Kombinatorik Nullstellensatz'ı, birçok uygulamasıyla birlikte, başlı başına bir araç olarak ifade etti [@alon1999]. J. Olson'ın, mertebesi bir asalın kuvveti olan gruplar hakkındaki teoremi 1969 tarihlidir [@olson1969].

B. Davis ve D. Maclagan 81 kartlı oyunun hikâyesini anlatır [@davismaclagan2003]. R. Meshulam 1995'te Fourier analizini cap kümelerine taşıdı [@meshulam1995], M. Bateman ve N. Katz da 2012'de bir adım daha ileri gitti [@batemankatz2012]. Mayıs 2016'da E. Croot, V. Lev ve P. Pach, $\mathbb{Z}_4^n$ hakkındaki makalelerini herkese açık hâle getirdi [@crootlevpach2017]. Aynı ay içinde J. Ellenberg ve D. Gijswijt, lemmanın $\mathbb{F}_3^n$ için nasıl kullanılacağını birbirinden bağımsız olarak buldu ve sonucu birlikte yayımladı [@ellenberggijswijt2017]. T. Tao simetrik biçimi 18 Mayıs 2016 tarihli bir yazısında verdi [@tao2016slice]. E. Naslund ve W. Sawin aynı yıl bunu ayçiçekleri için kullandı [@naslundsawin2017].

Alt sınırların kendi tarihi vardır. Y. Edel büyük cap kümelerini çarpımların birleşimleri olarak kurdu [@edel2004] ve F. Tyrrell bu çalışmayı sürdürdü [@tyrrell2023]. @ex:capm-dimension-150 içindeki üç küme, yöntemin en basit biçimiyle bir örneğidir. Daha sonraki rekorlar bilgisayar aramalarından gelir [@romeraparedes2024].

## Buradan nereye

Bölüm 12, verilen bir örüntüyü içermeyen kümeleri kapsayıcılarla sayar. D8 Toplamsal Kombinatorik, cap kümeleri için sınırı Fourier analizinin yanında kullanır ve @exr:capm-cauchy-davenport alıştırmasındaki Cauchy ve Davenport teoreminin asıl yeridir. D23, gelişleri sınırlamak için verilen bir nokta kümesi üzerinde sıfır olan polinomları kullanır.

## Başka kitaplar

Zhao, cap kümeleri için sınırı dilim rankıyla, diziler hakkındaki bir bölümde sunar [@zhao2023]. Jukna'nın kitabında polinom yöntemi ve kombinatorikte doğrusal cebir hakkında bölümler vardır [@jukna2011]. Alon'un özgün makalesi bu bölümden sonra kolay okunur [@alon1999].

Mathlib'de Kombinatorik Nullstellensatz, `MvPolynomial.combinatorial_nullstellensatz_exists_eval_ne_zero` adıyla vardır. Chevalley ve Warning teoremi, bir polinom için `char_dvd_card_solutions` adıyla vardır; birkaç polinom için bir biçimi de bulunur [@mathlib2026]. Bulabildiğimiz kadarıyla Mathlib'de dilim rankı da cap kümeleri için sınır da yoktur. S. Dahmen, J. Hölzl ve R. Lewis, Ellenberg ve Gijswijt'in sınırını 2019'da Lean'de denetledi [@dahmen2019].
