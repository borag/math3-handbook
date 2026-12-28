---
title: Özet
source: content/C9-cryptography/01-security-definitions/summary.md
source_hash: "21c2b6ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Simetrik şifre bir $(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$ üçlüsüdür (@def:secd-cipher) ve yalnızca anahtarı gizlidir (@def:secd-kerckhoffs). Harf sayımları $26!$ anahtarlı yerine koyma şifresini kırar, çakışma indeksi de bir Vigenère metninin periyodunu bulur (@alg:secd-coincidence).
- Mükemmel gizlilik, mesaj ile şifreli metnin bağımsız olduğunu, ya da herhangi iki mesajın şifreli metinlerinin aynı dağılıma sahip olduğunu söyler (@prop:secd-perfect-forms).
- Sonlu bir grup üzerindeki tek kullanımlık anahtar mükemmel gizlidir (@thm:secd-one-time-pad). Mükemmel gizli her şifrenin en az mesajları kadar anahtarı vardır (@thm:secd-shannon).
- Bir güvenlik oyunu, saldırganın ne yapabileceğini, ne gördüğünü ve ne zaman kazandığını belirler (@def:secd-game). Bir tahminin avantajı, iki dünyanın farkının yarısıdır (@prop:secd-two-forms).
- İki dağılımın en iyi ayırt edicisinin avantajı toplam varyasyon uzaklığıdır (@prop:secd-tv-optimal) ve hiçbir dönüşüm bu uzaklığı artırmaz (@prop:secd-tv-map).
- $k$ adımlı bir hibrit argümanda adımlardan en az biri avantajın en az $1/k$ kadarını taşır ve rastgele bir adımın beklenen değeri kesin olarak budur (@thm:secd-hybrid).
- Verimli, $\lambda$ cinsinden polinom zaman demektir; ihmal edilebilir ise sonunda her $\lambda^{-c}$ değerinin altında kalmak demektir (@def:secd-efficient, @def:secd-negligible). Toplamlar ortak bir sınır gerektirir (@prop:secd-negligible-rules).
- Bir indirgeme, bir saldırganı başka bir problemin çözücüsüne dönüştürür; bunun bir maliyeti ve bir kaybı vardır (@def:secd-reduction). Bir mesaj için güvenlik, 2 kayıpla anlamsal güvenlik verir (@thm:secd-semantic).
- $F$ dışında aynı olan iki oyun en çok $\Pr[F]$ kadar farklıdır (@lem:secd-difference).
- $\log(1/\delta)/(2\varepsilon^2)$ çalıştırmanın çoğunluğu, en çok $\delta$ olasılıklı bir durum dışında tahmini doğru yapar (@thm:secd-amplify).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$ | anahtar, şifreleme ve şifre çözme algoritmalarıyla birlikte bir şifre | @sec:secd-opening |
| $x \leftarrow S$ | sonlu bir $S$ kümesinden düzgün dağılımla yapılan rastgele bir seçim | @sec:secd-opening |
| $m \oplus k$ | aynı uzunluktaki iki kelimenin xor'u, yani bit bit 2 modülüne göre toplamları | @sec:secd-perfect |
| $\Pr[A]$ | bir güvenlik oyunundaki bir olayın olasılığı | @sec:secd-games |
| $\mathsf{G}$ | bir güvenlik oyunu | @sec:secd-reductions |
| $\mathcal{A}$, $\mathcal{C}$ | bir güvenlik oyununun bir saldırganı ve meydan okuyanı | @sec:secd-games |
| $\mathrm{Adv}(\mathcal{A})$ | bir saldırganın ya da bir ayırt edicinin avantajı | @sec:secd-games |
| $\Delta(X, Y)$ | iki dağılımın toplam varyasyon uzaklığı | @sec:secd-distinguish |
| $H_i$ | bir hibrit argümanın $H_0, \ldots, H_k$ hibritleri | @sec:secd-distinguish |
| $\lambda$, $1^\lambda$ | güvenlik parametresi ve her algoritmanın aldığı, $\lambda$ tane birden oluşan kelime | @sec:secd-efficient |
| $\mathcal{B}$ | bir indirgeme, yani başka bir saldırganı çalıştıran bir saldırgan | @sec:secd-reductions |
