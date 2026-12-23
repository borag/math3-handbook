---
title: "Ortalama ve noktasal ergodik teoremler"
source: content/N16-ergodic-theory/03-ergodic-theorems/index.md
source_hash: "33c5dd08"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$0$ ile $1$ arasında bir sayıyı $2$ tabanında yazın ve sayın. İlk $N$ basamağın ne kadarı $1$'dir? $\frac13 = 0.010101\ldots$ için bu oran $\frac12$'ye, $\frac17 = 0.001001\ldots$ için $\frac13$'e yakınsar. @fig:bkh-opening iki sayı daha gösterir. $\sqrt2 - 1$'in basamakları için oran $\frac12$ yakınında oturuyor gibi görünür. Dördüncü sayının, uzunlukları ikiye katlanan bir ve sıfır blokları vardır; oranı durmadan yükselip alçalır. Bunların hangisi olağan durumdur? Rastgele bir sayı seçerseniz oranın bir limiti var mıdır ve bu limit hangisidir?

::: figure fig:bkh-opening {fig=n16-bkh-opening width=0.95}
Dört sayının ilk $N$ ikili basamağı arasında $1$ basamağının oranı; $N$ logaritmik ölçekte $10^4$'e kadar gider.
:::

Basamaklar ikiye katlama dönüşümüyle okunur ve oran, bir yörünge boyunca alınan bir ortalamadır. Demek ki bu, bir sistem ve bir fonksiyon hakkında bir sorudur. Ergodik teoremler bu soruyu her sistem ve her integrallenebilir fonksiyon için yanıtlar: hemen hemen her nokta için ortalamanın bir limiti vardır ve bu limit, değişmez kümelere göre koşullu beklenen değerdir. Ergodik bir sistemde bu, hemen hemen her başlangıç noktası için integraldir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Hilbert uzayının bir büzülmesi için ortalama ergodik teoremi ispatlamak ve onu birçok büyük dönüş bulmak için kullanmak;
- maksimal ergodik teoremi ve noktasal ergodik teoremi ispatlamak;
- ergodik olmayan bir sistemin ortalamalarının limitini bulmak;
- hemen hemen her sayının normal olduğunu göstermek ve lojistik dönüşümün üssünü bulmak;
- alt toplamsal ergodik teoremi ispatlamak ve onu rastgele matrislerin çarpımlarına uygulamak;
- ortalamaların ne kadar hızlı yakınsadığını ve hangi fonksiyonlar için hızın $\frac1N$ olduğunu söylemek;
- ortalamaları ve bir en büyük Lyapunov üssünü hesaplamak ve sayıların neyi göstermediğini söylemek.

## Ön koşullar

Bölüm 1'den sistemlere, $U_T f = f \circ T$ operatörüne ve ergodikliğe (@def:mps-system, @def:mps-koopman, @thm:mps-ergodic-forms), Bölüm 2'den sindetik kümelere (@def:prc-syndetic) ihtiyacınız var. N6'dan yakınsaklık teoremlerine (@thm:mct-monotone, @thm:mct-fatou, @thm:mct-dominated) ihtiyacınız var. N7'den bir Hilbert uzayının ortogonal ayrışımına (@thm:hilb-decomposition), eşlenik operatöre (@def:sptr-hilbert-adjoint) ve zayıf yakınsak alt dizilere (@prop:wtop-sequential) ihtiyacınız var. P3'ten $\mathbb{E}[f \mid \mathcal{G}]$ koşullu beklenen değerine ve onun kurallarına (@thm:cexp-properties) ihtiyacınız var.

Bu bölümde $(X, \mathcal{B}, \mu, T)$ bir sistemdir, dolayısıyla $\mu(X) = 1$'dir. Sistem tersinir, standart ya da ergodik olmayabilir. Bir önerme daha fazlasını gerektirdiğinde bunu söyleriz. Fonksiyonlar gerçek ya da karmaşık değerlidir. Karmaşık bir $f$ için koşullu beklenen değer, gerçek kısım ve sanal kısım için ayrı ayrı alınır.
