---
title: "Notlar"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/notes.md
source_hash: "40ef4528"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann 1857'de bir yüzeyi basit bağlantılı yapan kesimleri saydı [@riemann1857]. Kapalı yönlendirilebilir bir yüzey için bu bağlantılılık mertebesi, cinsin iki katıdır. Möbius 1863'te uzaydaki her kapalı yönlendirilebilir yüzeyin kulplu bir küreyle ilişkili olduğunu gösterdi [@mobius1863]. Listing ve Möbius tek taraflı şeridi aşağı yukarı aynı zamanda buldu ve Listing, Euler'in $V - E + F = 2$ formülünü uzaydaki komplekslere genelleştirdi [@listing1862].

Dehn ve Heegaard 1907'de Klein'ın ansiklopedisi için analysis situs maddesini yazdı [@dehn1907]. Hücrelerden kompleksler kurdular, bir yüzeyin çokgenini yapıştırdılar ve kelimesini, @sec:cw-classification kısmındaki gibi, kesme ve yapıştırmayla bir normal biçime indirgediler. Brahana 1921'de indirgemenin ilk tam ispatını verdi [@brahana1921]; değişmezler olarak Betti sayılarını ve burulma katsayılarını kullandı. Bu değişmezler, @prop:cw-surface-groups önermesindeki değişmelileştirmenin rankı ve burulmasıdır. Kerékjártó'nun 1923 tarihli kitabı [@kerekjarto1923] topoloji üzerine ilk kitaptı ve açık yüzeyleri de sınıflandırdı. Radó 1925'te her yüzeyin bir üçgenlemesi olduğunu ispatladı [@rado1925]; bu, bütün kapalı yüzeylerin sınıflandırılmasındaki son boşluğu kapattı.

Whitehead 1949'da CW komplekslerini tanımladı [@whitehead1949]. C, kapanışı sonlu (closure finite) anlamına gelir: her kapalı hücre yalnızca sonlu sayıda hücreyle kesişir. W, @def:cw-complex tanımının 3. koşulundaki zayıf topolojiyi (weak topology) gösterir. CW kompleksleri arasındaki, bütün homotopi grupları üzerinde izomorfizmalar indükleyen bir dönüşümün bir homotopi denkliği olduğunu ispatladı. CW kompleksleri homotopi teorisinin standart uzayları oldu.

## Buradan nereye

Bölüm 6 homolojiyi simplekslerden kurar ve ilk örnekleri, @sec:cw-surfaces kısmındaki simidin, $\mathbb{R}P^2$'nin ve Klein şişesinin üçgenlere bölünmüş hâlleridir. Bölüm 6 ayrıca $H_1$'in $\pi_1$'in değişmelileştirmesi olduğunu ispatlar, bu yüzden @prop:cw-surface-groups her kapalı yüzeyin $H_1$'ini hesaplar. Bölüm 8 homolojiyi bir CW kompleksinin hücrelerinden, her hücre için bir serbest üreteçle hesaplar. Orada hücrelerin sayıları, herhangi bir sonlu CW kompleksinin Euler karakteristiğine dönüşür ve $\mathbb{R}P^n$, $\mathbb{C}P^n$ ve kapalı yüzeyler başlıca örneklerdir. Bölüm 11 kapalı manifoldlar için Poincaré dualitesini ispatlar ve @thm:cw-classification teoreminin yüzeyleri onun ilk sınavıdır.

Mathlib'de [@mathlib2026] bir topolojik uzaydaki bir CW kompleksi `Topology.CWComplex`'tir; bu, göreli `Topology.RelCWComplex` kavramının özel bir durumudur. İskeletler `RelCWComplex.skeleton` ve `skeletonLT`, alt kompleksler `RelCWComplex.Subcomplex`'tir. Sonlu bir kompleks, `finite_iff_finite_cells` ile birlikte `RelCWComplex.Finite`'tır ve `isCompact_closedCell`, @exr:cw-lean-closed-cell alıştırmasındaki olgudur. Uzaylar kategorisinin kendi soyut biçimi, `TopCat.CWComplex`, vardır. @thm:cw-hep teoreminin homotopi genişleme özelliği ve yüzeylerin sınıflandırılması henüz Mathlib'de yoktur.

## Başka kitaplar

Massey [@massey1991, Bölüm 1], sınıflandırmayı bu bölümün yaptığı gibi kesme ve yapıştırmayla ispatlar ve sınırı olan yüzeyleri de ele alır. Hatcher [@hatcher2002, Bölüm 0] CW komplekslerini birçok resimle tanıtır ve kitabının eki bunların topolojik özelliklerini, bu arada Hausdorff özelliğini ve yerel büzülebilirliği ispatlar. Stillwell [@stillwell1993] konunun tarihini çokgenlerin kelimeleriyle ve yüzeylerin gruplarıyla anlatır.
