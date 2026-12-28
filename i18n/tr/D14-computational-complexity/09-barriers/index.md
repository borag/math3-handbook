---
title: "Engeller: görelileştirme, doğal ispatlar ve cebirselleştirme"
source: content/D14-computational-complexity/09-barriers/index.md
source_hash: "8b66b2eb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Biri size $\mathrm{P} \neq \mathrm{NP}$ için yüz sayfalık bir ispat veriyor. Her satırı kontrol etmeden önce bir test yapabilirsiniz. İspattaki her makineye yeni bir araç verin: makine bir adımda bir kelimenin $\mathrm{TQBF}$ kümesinde olup olmadığını sorabilsin. Her satır doğru kalıyorsa ispat yanlıştır. Çünkü o zaman ispat $\mathrm{P}^{\mathrm{TQBF}} \neq \mathrm{NP}^{\mathrm{TQBF}}$ olduğunu da gösterirdi, oysa bu iki sınıf eşittir (@fig:barr-worlds).

::: figure fig:barr-worlds {fig=d14-barr-worlds width=0.95}
Makinelerin sorabildiği iki küme. Solda $\mathrm{TQBF}$; $\mathrm{P}$, $\mathrm{NP}$ ve $\mathrm{PSPACE}$ sınıflarını eşit yapar. Sağda @thm:phie-baker-gill-solovay teoreminin $B$ kümesi $\mathrm{P}$ ile $\mathrm{NP}$ sınıflarını ayrı tutar. Her iki resimde de doğru olan bir ispat, hangisinin bizimki olduğuna karar veremez.
:::

Bir *engel*, ispatlar hakkında bir teoremdir: belli bir özelliği olan bir ispat $\mathrm{P} = \mathrm{NP}$ sorusunu karara bağlayamaz. Bu bölüm bunlardan üçünü ispatlar. Birincisi, makineleri kapalı kutular olarak ele alan ispatlar hakkındadır. İkincisi, zor fonksiyonların ortak bir özelliğini bulan ispatlar hakkındadır ve bir varsayıma ihtiyaç duyar. Üçüncüsü, polinomlar hakkındaki soruları da cevaplayan kapalı kutular hakkındadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir teoremin her kâhinle geçerli olup olmadığını söylemek ve bir ispatın bir kâhinle geçersiz kaldığı satırı bulmak;
- rastgele bir kâhin için olasılıklar hesaplamak ve sınıfları $1$ olasılıkla ayırmak;
- verilen bir alt sınır için bir doğal ispatın üç koşulunu kontrol etmek;
- belli sözde rastgele fonksiyonlar varsa doğal ispatların her polinomun üzerinde bir sınır vermediğini ispatlamak;
- en küçük devrenin büyüklüğünü hesaplamak kolaysa bundan ne çıktığını açıklamak;
- kelimeler üzerindeki bir fonksiyonu sonlu bir cisim üzerinde bir polinoma genişletmek ve bir kelimeyi gizleyen, polinomlu bir kâhin kurmak.

## Ön koşullar

Zaman için köşegen argümanını (@sec:tihi-hierarchy), kâhinleri ve $\mathrm{P}$ ile $\mathrm{NP}$ için iki kâhini (@sec:phie-oracles, @sec:phie-two-oracles), devrelerin büyüklüğünü ve sayma ispatını (@sec:ckts-classes, @sec:ckts-counting) bilmeniz gerekir. F1'den bir asal modülüne göre aritmetiği bilmeniz gerekir. Başka sonlu cisimler @sec:barr-algebrization kısmında ortaya çıkar ve orada her zaman $p$ elemanlı cismi düşünebilirsiniz.
