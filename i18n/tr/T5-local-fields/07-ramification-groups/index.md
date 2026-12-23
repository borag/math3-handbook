---
title: "Dallanma grupları"
source: content/T5-local-fields/07-ramification-groups/index.md
source_hash: "a8bb794e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}_2(\zeta_8)$ ve $\mathbb{Q}_2(\sqrt5, \sqrt3)$ cisimlerinin $\mathbb{Q}_2$ üzerindeki Galois grupları aynıdır. $x^3 - 2$ ve $x^3 - 3$'ün $\mathbb{Q}_3$ üzerindeki parçalanma cisimlerinin grupları da dallanma indeksleri de aynıdır. Yine de bu cisimler farklıdır ve aritmetik bir değişmez bunu görmelidir. Fikir, her otomorfizmanın cismin elemanlarını ne kadar uzağa taşıdığını ölçmektir. Bu, @fig:lrmg-chain içindeki gibi, numaralı bir alt gruplar zinciri verir.

::: figure fig:lrmg-chain {fig=t5-lrmg-chain width=0.95}
Dallanma gruplarının zinciri, bölüm grupları ve cisimlerle birlikte. $G/G_0$, kalan sınıfı cismi genişlemesinin grubudur. $G_0/G_1$, $\ell^\times$'in bir alt grubuna, sonraki her bölüm grubu ise $\ell$'nin bir alt grubuna izomorftur. $L^{G_0} = L_0$ cismi, $K$'nin $L$ içindeki en büyük dallanmamış genişlemesidir, $L^{G_1}$ ise en büyük uysal genişlemesidir.
:::

Bölüm 6 bir genişlemeyi dallanmamış bir adıma ve tam dallanan bir adıma ayırdı. Uysal genişlemeleri tümüyle betimledi. Bu bölüm vahşi kısma, yani kalan sınıfı cisminin $p$ karakteristiğinin dallanma indeksini böldüğü duruma bakar. Zincirin yapısını ve onunla birlikte bir yerel cisim üzerindeki Galois grupları için güçlü bir kısıtlama buluyoruz: bu gruplar çözülebilirdir. Sonra zincirin bir cisimler kulesinde nasıl davrandığını soruyoruz. Herbrand'ın bulduğu bir numara değişikliği, zinciri bölüm grupları için kullanılabilir yapar.

Sonunda zincir, normlar üzerine bir soruyu cevaplar. Derecesi bir $r$ asalı olan devirli bir $L/K$ genişlemesi için normlar, $K^\times$ içinde indeksi $r$ olan bir alt grup oluşturur. Zincirin sıçraması, birimlerin hangi düzeyinde bir normun var olmayabileceğini söyler. Bu, sınıf cismi teorisinin ilk adımıdır ve T6 buradan başlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yerel cismin bir Galois genişlemesi için dallanma gruplarını ve onların sıçramalarını hesaplamak;
- zincirin bölüm gruplarını betimlemek ve onları, bazı Galois gruplarını dışlamak için kullanmak;
- Herbrand fonksiyonunu hesaplamak ve alt numaralama ile üst numaralama arasında geçiş yapmak;
- bir alt cismin ya da bir bileşik cismin sıçramalarını yeni hesaplar yapmadan bulmak;
- derecesi asal olan devirli bir genişlemenin norm grubunu bulmak;
- sıçramaları bir Eisenstein polinomunun Newton çokgeninden okumak.

## Ön koşullar

Bölüm 3'ten kökler için Newton yöntemi (@prop:lhen-newton), Bölüm 4'ten birimlerin filtrasyonu (@prop:lcdv-filtration) ve $\mathbb{Q}_2$'nin kare sınıfları (@ex:lcdv-square-classes-two) gerekir. Bölüm 5'ten, tabanıyla birlikte $n = ef$ formülü (@thm:lext-ef) ve Newton çokgeni (@thm:lext-newton-polygon) gerekir. Bölüm 6'dan bir genişlemenin dallanmamış kısmı (@cor:lunr-inertia-field), Eisenstein polinomları (@thm:lunr-eisenstein) ve birim köklerin cisimleri (@thm:lunr-cyclotomic) gerekir. A5'ten Galois teorisi gerekir. @cor:lrmg-infinite sonsuz Galois gruplarını da kullanır.

Bu bölümde $K$, ayrık değerlemeli bir tam cisimdir ve $k$ onun kalan sınıfı cismidir. Sonlu bir $L/K$ genişlemesi için $L$'nin kalan sınıfı cismi $\ell$'dir. $v_L$ değerlemesi normalleştirilmiştir: $L$'nin bir $\Pi$ yerel üreteci için $v_L(\Pi) = 1$'dir.
