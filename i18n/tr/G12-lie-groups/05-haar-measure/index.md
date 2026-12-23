---
title: "Haar ölçüsü"
source: content/G12-lie-groups/05-haar-measure/index.md
source_hash: "ad9c6fb2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bilgisayar programı bir topu, hiçbir konum tercih edilmeyecek biçimde, rastgele döndürmelidir. Ekseni küre üzerinde rastgele, sonra da $0^\circ$ ile $180^\circ$ arasındaki bir açıyı rastgele seçebilirsiniz. Bu adil görünür ama değildir. Küçük dönmeler fazlasıyla sık çıkar. Adil bir seçim için açının yoğunluğu $[0, \pi]$ üzerinde $(1 - \cos\theta)/\pi$'dir ve ortalaması yaklaşık $126.48^\circ$'dir (@fig:lhaa-opening).

::: figure fig:lhaa-opening {fig=g12-lhaa-opening width=1.0}
Rastgele bir dönmenin $\theta$ açısının iki dağılım için yoğunluğu. Kesikli çizgi, açının düzgün dağıldığı, ortalaması $90^\circ$ olan dağılımdır. Düz çizilen $(1 - \cos\theta)/\pi$ eğrisi, hiçbir dönmeyi tercih etmeyen biricik dağılıma aittir ve ortalaması $126.48^\circ$'dir.
:::

Adil seçim, $SO(3)$ grubu üzerinde, sabit tutulan bir dönmeyle çarptığımızda değişmeyen bir ölçüdür. Her Lie grubunun böyle bir ölçüsü vardır ve bu ölçü bir çarpan farkıyla biriciktir. Onunla kompakt bir grup üzerinde ortalamalar alabiliriz. Bir ortalama, herhangi bir iç çarpımı grubun koruduğu bir iç çarpıma dönüştürür. Sonraki bölümlerin aracı budur.

Kısım 5.1 ve 5.2 değişmez ölçüyü kurar ve biricik olduğunu ispatlar. Kısım 5.3 soldan ve sağdan çarpmayı karşılaştırır, Kısım 5.4 koordinatlarda formüller verir ve Kısım 5.5 ölçüyü $G/H$'ye taşır. Kısım 5.6 kompakt bir grup üzerinde ortalamalar alır. Kısım 5.7 ve 5.8 rastgele ortogonal matrisler üretir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Lie grubunun sol ve sağ Haar ölçüsünü koordinatlarda yazmak;
- modüler fonksiyonu hesaplamak ve bir grubun unimodüler olup olmadığına karar vermek;
- $G/H$'nin değişmez bir ölçüsü olup olmadığına karar vermek ve $G$ üzerinde iki adımda integral almak;
- bir iç çarpımı kompakt bir grup altında değişmez yapmak;
- bir Lie cebirinin kompakt bir gruba ait olup olmadığına karar vermek;
- rastgele bir ortogonal matris üretmek ve programı test etmek.

## Ön koşullar

Bölüm 1'den: adjoint temsil. Bölüm 2'den: üstel dönüşümün türevi. Bölüm 3'ten: kapalı alt gruplar ve $G/H$ manifoldu. N6'dan: Fubini teoremi, değişken değiştirme ve Bölüm 12'deki Riesz teoremi. G4'ten: diferansiyel formlar ve integralleri. A9'dan: Killing formu.
