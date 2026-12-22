---
title: "Hücresel homoloji ve Euler karakteristiği"
source: content/G5-algebraic-topology/08-cellular-homology/index.md
source_hash: "1b41c988"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yirmiyüzlünün $12$ köşesi, $30$ ayrıtı ve $20$ üçgeni vardır ve $12 - 30 + 20 = 2$'dir. Küre, bir noktadan ve bütün sınırı o noktaya yapıştırılmış bir diskten de kurulabilir ve $1 - 0 + 1 = 2$'dir (@fig:cell-opening). İki sayım aynıdır ve bu bölüm bunun nedenini açıklar. Bir CW kompleksinin her hücresi, bir zincir kompleksinin bir üretecini verir. Bu küçük kompleksin homolojisi, uzayın tekil homolojisidir, dolayısıyla hücrelerin alterne sayımı yalnızca uzaya bağlıdır.

::: figure fig:cell-opening {fig=g5-cell-opening width=0.8}
Küre üzerinde iki hücre yapısı. (a) $12$ köşesi, $30$ ayrıtı ve $20$ üçgeniyle yirmiyüzlü; küre üzerine radyal izdüşümü bir CW kompleksidir. (b) Bir $v$ $0$-hücresi ve bir $2$-hücre, yani bütün sınırı $v$'ye giden bir disk. İkisi de $2$ alterne sayımını, yani $S^2$'nin Betti sayılarının $1 - 0 + 1$ alterne toplamını verir.
:::

Tekil homoloji her uzay için tanımlıdır, ama zincir grupları bütün $\Delta^n \to X$ dönüşümleri üzerinde serbesttir ve bunlar hesap yapılamayacak kadar çoktur. Simpleksel homoloji sonludur, ama $\mathbb{R}P^3$'ün ya da cinsi $2$ olan bir yüzeyin üçgenlemesi çok sayıda simpleks gerektirir. Hücresel homoloji sonluluğu korur ve simplekslerden vazgeçer. $\mathbb{R}P^n$ projektif uzayının her boyutta bir hücresi vardır ve homolojisi, $0$ ve $2$ olan $n$ tam sayıdan gelir.

Bir hücrenin sınırı bir kürenin bir dönüşümüdür ve hücresel sınırdaki tam sayılar $S^{k-1} \to S^{k-1}$ dönüşümlerinin dereceleridir. Kısım 8.1 kürenin iki hücre yapısını karşılaştırır. Kısım 8.2 dereceyi, Bölüm 7'deki $H_n(S^n)$ üreteciyle tanımlar ve $S^n$ küresinin sıfırı olmayan bir teğet alanının yalnızca $n$ tek sayı iken bulunduğunu ispatlar. Kısım 8.3 hücresel zincir kompleksini kurar, homolojisinin tekil homoloji olduğunu ispatlar ve sınırını derecelerle hesaplar. Kısım 8.4 projektif uzayların, mercek uzaylarının, Bölüm 3'teki kelimelerin yüzeylerinin ve kürelerin çarpımlarının homolojisini hesaplar. Kısım 8.5 sonlu bir CW kompleksinin Euler karakteristiğinin, Betti sayılarının alterne toplamı olduğunu ispatlar. Kısım 8.6 hücresel yaklaşım teoremini ifade eder ve Kısım 8.7 bölümü G3'ün Gauss-Bonnet teoremine ve vektör alanlarının indeksine bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir $S^n \to S^n$ dönüşümünün derecesini yerel derecelerden hesaplamak ve bunu yansımalar, antipodal dönüşüm ve sabit noktasız dönüşümler için kullanmak;
- hangi $n$'ler için $S^n$ küresinin sıfırı olmayan bir teğet alanı olduğuna karar vermek;
- bir CW kompleksinin hücresel zincir kompleksini kurmak ve sınırını yapıştırma dönüşümlerinin derecelerinden hesaplamak;
- $\mathbb{R}P^n$'nin, $\mathbb{C}P^n$'nin, mercek uzaylarının, $M_g$ ve $N_h$ yüzeylerinin, $S^n \times S^m$'nin ve $T^n$ simidinin homolojisini elle ve Go paketi `cellular` ile hesaplamak;
- sonlu bir CW kompleksinin Euler karakteristiğinin yalnızca homotopi tipine bağlı olduğunu ispatlamak ve onu çokyüzlüler ve örtü uzayları için kullanmak;
- hücresel yaklaşım teoremini ifade etmek ve onu kullanarak, $k < n$ olan $S^k \to S^n$ dönüşümlerinin sabit dönüşümlere homotop olduğunu göstermek.

## Ön koşullar

Bölüm 7'den bir çiftin ve bir üçlünün uzun tam dizisine (@thm:exc-long-exact, @prop:exc-pair-sequence), eksizyona ve iyi çiftlere (@thm:exc-excision, @prop:exc-good-pair-quotient), kürelerin homolojisine (@thm:exc-spheres) ve süspansiyona (@prop:exc-suspension) ihtiyacınız var. Bölüm 6'dan bir sınır matrisinin Smith normal biçimine (@thm:shom-snf-homology), homotopi değişmezliğine (@thm:shom-homotopy-invariance), Betti sayılarına (@def:shom-betti) ve Hurewicz teoremine (@thm:shom-hurewicz) ihtiyacınız var. Bölüm 5'ten CW komplekslerine ve karakteristik dönüşümlerine (@def:cw-complex, @def:cw-characteristic-map), projektif uzayların ve mercek uzaylarının hücrelerine (@prop:cw-projective, @prop:cw-lens) ihtiyacınız var. Ayrıca bir kelimenin yüzeyine (@prop:cw-word-surface) ve bir komplekste kompakt kümelere (@thm:cw-compact-finite) ihtiyacınız var. Bölüm 2 ve 4'ten çemberdeki bir ilmeğin derecesine (@def:fgrp-loop-degree) ve yükseltme ölçütüne (@thm:covr-lifting-criterion) ihtiyacınız var. A2'den tam dizilerde ranka ve sıfırlığa (@cor:quo-alternating-sum), A3'ten ise Schreier indeks formülüne (@prop:pres-schreier-index) ihtiyacınız var.
