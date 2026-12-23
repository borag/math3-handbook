---
title: "Pozitif karakteristikli yerel cisimler"
source: content/T5-local-fields/10-positive-characteristic/index.md
source_hash: "d8177190"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tam sayı ile sonlu bir cisim üzerindeki bir polinom benzer davranır. İkisi de kalanlı bölünebilir, ikisinin de tek türlü çarpanlaması vardır ve ikisinin de sonlu kalan sınıfı halkaları vardır. $\mathbb{Q}$ ve $\mathbb{F}_q(t)$ kesirler cisimlerinin yerleri vardır ve bu yerlerdeki tamlamalar yerel cisimlerdir. @fig:lpos-opening içinde iki sütun yan yana durur.

::: figure fig:lpos-opening {fig=t5-lpos-opening width=0.95}
$\mathbb{Q}$'nun ve $\mathbb{F}_3(t)$'nin yerleri ve tamlamaları. Bir yerin üstündeki çubuk, kalan sınıfı cisminin eleman sayısını gösterir. $\mathbb{Q}$'nun, $2, 3, 5, 7, \dots$ listesindeki her sayı için birer yeri ve kalan sınıfı cismi olmayan tek bir yeri vardır. $\mathbb{F}_3(t)$'nin $3$ elemanlı dört, $9$ elemanlı üç yeri vardır ve bütün yerleri aynı türdendir.
:::

Şimdiye kadar $K$ harfi iki tür yerel cismin de yerine geçti ve ispatların çoğu bir fark görmedi. Bu bölüm bu fark üzerinedir. Sağ sütunda birçok soru kolaylaşır. Zeta fonksiyonu yalnız bir kutbu olan bir kesirdir ve karşılıklılık yasası, kökler üzerinden bir çarpımdan on satırda çıkar. Riemann hipotezi orada bir teoremdir. Ama yeni bir şey de vardır. $\mathbb{F}_2((t))$ gibi bir cismin sonsuz sayıda kuadratik genişlemesi vardır ve bunlardan yalnız biri ayrılabilir değildir.

@sec:lpos-c2 ve @sec:lpos-terjanian kısımları, çok bilinmeyenli denklemler üzerine bir soru sorar. $\mathbb{F}_q((t))$ üzerinde, derecesi $d$ olan ve $d^2$'den çok değişkeni olan her formun aşikâr olmayan bir sıfırı vardır. Emil Artin aynısını $\mathbb{Q}_p$ için bekliyordu. $d = 2$ için haklıydı, $d = 4$ için ise değildi. Bunu ispatlayan bir form gösteriyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{F}_q(t)$'nin, bir kuadratik genişlemede parçalanan ya da dallanan yerlerini bulmak;
- $\mathbb{F}_q((t))$ üzerindeki bir $y^p - y = a$ denklemini indirgenmiş biçimine getirmek ve dallanmayı ondan okumak;
- polinomlar için karşılıklılık yasasını ispatlamak ve onunla sembolleri hesaplamak;
- $\mathbb{F}_q(t)$'nin bir kuadratik genişlemesinin L-fonksiyonunu hesaplamak;
- $\mathbb{F}_q(t)$'nin genişlemelerini Carlitz polinomlarının sıfırlarından kurmak;
- sonlu bir cisim ya da $\mathbb{F}_q((t))$ üzerindeki bir formun aşikâr olmayan bir sıfırı bulunmak zorunda olup olmadığına, değişkenleri sayarak karar vermek.

## Ön koşullar

Bölüm 1'den $\mathbb{F}_q(t)$'nin yerleri (@thm:labs-rational-places), Bölüm 4'ten tamlamalar (@ex:lcdv-completion-function-field) gerekir. Bölüm 5'ten bir genişlemenin yerleri (@thm:lext-tensor), Bölüm 6'dan Eisenstein polinomları (@thm:lunr-eisenstein) gerekir. @sec:lpos-artin-schreier kısmı Bölüm 7'nin dallanma gruplarını ve Bölüm 8'in Hilbert formülünü kullanır. A5'ten $y^p - y = a$ genişlemeleri (@prop:kumm-artin-schreier) ve resültant (@def:splf-resultant) gerekir.

Bu bölümde $q$, bir $p$ asalının bir kuvvetidir, $A = \mathbb{F}_q[t]$ ve $F = \mathbb{F}_q(t)$'dir. $a \neq 0$ olan $a \in A$ için $\lvert a \rvert = q^{\deg a}$ yazıyoruz. Bu, $A/(a)$'nın eleman sayısıdır. $P$ ve $Q$ harfleri $A$'daki monik indirgenemez polinomların yerine geçer; $F_P$ ve $F_\infty$ ise $F$'nin tamlamalarıdır.
