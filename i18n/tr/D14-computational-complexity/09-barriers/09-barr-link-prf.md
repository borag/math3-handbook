---
title: "Bağlantı: sözde rastgele fonksiyonlar"
source: content/D14-computational-complexity/09-barriers/09-barr-link-prf.md
source_hash: "ad87fcef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım C9 Kriptografi okurları içindir. Sonraki bölümler bu kısma dayanmaz.

## Bir üreteçten bir aileye {#sec:barr-link-ggm link=C9}

@thm:barr-razborov-rudich, anahtarlı bir fonksiyon ailesi varsayar. C9 böyle aileleri üreteçlerden kurar. Bir $G$ üreteci $\lambda$ bitlik bir tohumu iki katına çıkarır ve GGM ağacı, her düzeyde girdinin bir bitini kullanarak anahtardan bir yaprağa iner (@alg:owfn-ggm). $\lambda = k$, $k$ bitlik girdiler ve değer olarak yaprağın ilk bitini alın. O zaman bir değer $G$'nin $k$ çalışmasına mal olur. $G$ polinom zamanda çalışıyorsa @thm:ckts-from-machines, $F_k$ için polinom büyüklükte devreler verir, dolayısıyla aile $\mathrm{P/poly}$ içindedir.

Güvenlik başka bir konudur. C9'da bir saldırgan verimlidir ve avantajı ihmal edilebilir olmalıdır (@def:owfn-prf). @def:barr-family daha fazlasını ister: $2^{k^\varepsilon}$ büyüklüğünde testler ve $2^{-k^\varepsilon}$'nin altında bir avantaj. @thm:owfn-ggm teoreminin kesin biçimi, bunu o kadar güçlü bir üreteçten verir. Bütün büyük $k$'ler için, büyüklüğü $2^{k^\delta}$ olan hiçbir devrenin $G$'ye karşı $2^{-k^\delta}$'lik bir avantajı olmadığını varsayalım. Büyüklüğü $S = 2^{k^\varepsilon}$ olan bir $C$ testinin avantajı $a \geq 2^{-k^\varepsilon}$ olsun. Test en çok $q \leq S$ soru sorar. İspattaki ayırt edicinin avantajı $a / (qk) \geq 2^{-2k^\varepsilon} / k$'dir. Ayırt edici rastgele kelimeler çeker, ama bunların en az bir seçimi en az ortalama kadar iyidir ve bu seçimi devreye sabitler olarak koyarız. Büyüklüğü, $S$ artı $G$ için bir devrenin $qk$ kopyasıdır, yani $2^{k^\varepsilon}$ çarpı $k$'nin bir polinomudur. $\varepsilon < \delta / 2$ ve büyük $k$ için iki sayı birlikte $G$ üzerine olan varsayımla çelişir. Demek ki aile, büyüklüğü $2^{k^\varepsilon}$ olan devrelere karşı sözde rastgeledir.

Tek yönlü bir fonksiyondan bir üretece giden adım da C9'dadır (@prop:owfn-hill). Bu adım büyüklükte daha çok kaybettirir, ama üsteki bir $k^\varepsilon$ kuvveti sağ kalır. Razborov ve Rudich, burada bizim yaptığımız gibi, bir üreteçten başlar [@razborovrudich1997].

::: check chk:barr-link-prf
1. Aile neden bir yaprağın yalnızca ilk bitini kullanır? $k$ bitin hepsiyle @def:barr-family içinde ne değişirdi?
2. @thm:owfn-ggm ispatı rastgele kelimeler kullanır. Bir devre neden onların yerine sabit kelimeler kullanabilir?
:::
