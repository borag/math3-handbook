---
title: Kuantum hesaplama ve BQP
source: content/D14-computational-complexity/08-quantum/index.md
source_hash: "6993eee9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilesiz bir parayı iki kez atın. İkinci atış birincisini geri almaz: yazı ile tura yine eşit olasılıklıdır. Kuantum makinesinin öyle bir kapısı vardır ki, bir adımdan sonra bakarsak o da $0$ ile $1$'i eşit olasılıklı yapar. Ama onu iki kez uygulayıp yalnızca en sonda bakarsak, her zaman başladığımız $0$'ı görürüz (@fig:bqpc-paths). İkinci bir para atışı birincinin rastgeleliğini nasıl kaldırabilir?

::: figure fig:bqpc-paths {fig=d14-bqpc-paths width=1}
$0$'dan iki adım. Solda, hilesiz bir para iki kez atılıyor ve her yolun olasılığı $\frac14$'tür. Sağda, kuantum parası: bir yolun yanındaki sayı onun genliğidir. $1$'e giden iki yol birbirini götürür.
:::

Cevap şudur: bu makine, yolları boyunca işaretli sayıları toplar ve ancak en sonda kare alır. Bu bölümde bu biçimde çalışan devreleri ve onların polinom zamanda çözdüğü problemlerin $\mathrm{BQP}$ sınıfını tanımlıyoruz. Yolları sayarak $\mathrm{BQP}$ için bir üst sınır ispatlıyoruz. Kâhinlerle, işaretlerin neler yapabileceğini ve neler yapamayacağını gösteriyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- birkaç kübitin durumlarıyla hesap yapmak ve bir ölçümün olasılıklarını bulmak;
- bir Boole devresini, çöp bırakmayan bir Toffoli kapıları devresine dönüştürmek;
- bir kümenin ne zaman $\mathrm{BQP}$ içinde olduğunu kesin olarak söylemek ve $\mathrm{BPP} \subseteq \mathrm{BQP} \subseteq \mathrm{PP}$ olduğunu ispatlamak;
- Simon algoritmasıyla gizli bir kelimeyi bulmak ve rastgele seçimler yapan makinelerin üstel sayıda soruya ihtiyaç duyduğunu göstermek;
- $N$ yer arasında bir kuantum aramasının en az $\frac{1}{12} \sqrt{N}$ soru gerektirdiğini ispatlamak;
- $\mathrm{BQP}$'yi $\mathrm{BPP}$'den ve $\mathrm{NP}$'den ayıran kâhinler kurmak.

## Ön koşullar

$\mathrm{BPP}$ ve $\mathrm{PP}$ sınıflarını (@sec:bppr-classes), çoğunluk oylamasını (@sec:bppr-amplify), kâhinli makineleri (@sec:phie-oracles) ve $\mathrm{\#P}$ sınıfını (@sec:shrp-class) bilmeniz gerekir. A1'den ortogonal matrisleri (@def:orthogonal-matrix) bilmeniz gerekir. Fizik bilgisi gerekmez.
