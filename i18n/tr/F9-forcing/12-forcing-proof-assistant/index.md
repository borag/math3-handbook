---
title: Bir ispat asistanında zorlama
source: content/F9-forcing/12-forcing-proof-assistant/index.md
source_hash: "33365f9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cohen teoreminin bir ispatında, yazara güvenmek zorunda olduğunuz birçok yer vardır. Formül bu model için mutlak mı? Ad $M$'de mi? Yerine koyma aksiyomunun bu örneği orada geçerli mi? *İspat asistanı*, kimseye güvenmeyen bir programdır. Her tanımı ve her ispatı onun dilinde yazarsınız, o da her adımı denetler.

Jesse Han ve Floris van Doorn, süreklilik hipotezinin bağımsızlığını böyle bir programa, Lean 3'e verdi ve ispatı 2020'de yayımladı. Emmanuel Gunther, Miguel Pagano, Pedro Sánchez Terraf ve Matías Steinberg, böyle bir ispatın iki modelini, yani CH'yi sağlayan ve CH'yi sağlamayan sayılabilir geçişken modelleri, başka bir programda, Isabelle/ZF'de kurdu. Bu bölüm her iki projeyi de açıklar. İspat asistanlarıyla ilgili bir deneyiminizin olması gerekmez. Lean 4 parçaları, matematiğin yanında duran kısa örneklerdir.

@fig:fpax-opening ile gösterildiği gibi, çalışmanın üç katmanı vardır. En alt katman programın mantığıdır, bir *tip teorisi*dir. Onun içinde, kümeler gibi davranan ağaçlardan modeller kurarız ve formüllerin ve ispatların veri olduğu ZFC teorisini kurarız. Sağlamlık üzerine bir teorem üstteki iki katmanı birleştirir.

::: figure fig:fpax-opening {fig=f9-fpax-opening width=0.95}
Üç katman. En alttaki tip teorisi, denetleyicinin dilidir. Sağlamlık, ZFC'deki bir ispattan modeller hakkında bir önermeye götürür.
:::

Yöntemdeki bir değişiklik işi kısaltır. Lean'deki ispatın modellerinde ne bir $G$ filtresi ne de sayılabilir bir $M$ vardır. Her cümle bir tam Boole cebirinde bir *değer* alır ve CH'nin değeri $0$'dır. Bu yüzden bu bölüm aynı zamanda Cohen teoreminin ikinci bir ispatıdır ve onu bilgisayarlara hiç ilgi duymadan da okuyabilirsiniz.

Kısım 12.1-12.3, programa nelerin söylenmesi gerektiğini anlatır, kümeleri ağaç olarak ve formülleri veri olarak kurar. Kısım 12.4'te ağaçlar bir Boole cebirinde değerler alır. Kısım 12.5, ZFC'nin her aksiyomunun değerinin $1$ olduğunu ispatlar, Kısım 12.6 ise CH'ye $0$ değerini verir. Kısım 12.7, Isabelle'deki çalışma hakkındadır. Kısım 12.8, değiştirmeniz için hazırlanmış, Lean 4'te küçük bir kütüphanedir. Kısım 12.9, bu cildin hangi teoremlerinin bir makine tarafından denetlendiğini listeler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- “CH, ZFC'den bağımsızdır” cümlesinin, yalnızca tipleri ve terimleri bilen bir program için ne anlama geldiğini söylemek;
- bir kümeyi ağaç olarak çizmek ve iki ağacın aynı küme olup olmadığına karar vermek;
- bir formülü ve bir türetimi veri olarak yazmak ve CH'nin bağımsızlığını Lean'de ifade etmek;
- sonlu adlar için $\sigma = \tau$ ve $\sigma \in \tau$ ifadelerinin Boole değerlerini hesaplamak;
- ZFC aksiyomlarının değerinin $1$ olduğunu, her aksiyomun gerektirdiği adla ispatlamak;
- $2^{\omega_2 \times \omega}$ uzayının düzenli açık kümeler cebiri için CH'nin değerinin $0$ olduğunu ispatlamak;
- Boole değerleriyle gidilen yolu ve sayılabilir geçişken modellerle gidilen yolu karşılaştırmak;
- kısmi sıralı kümeler, adlar ve Δ-sistemleri hakkında Lean 4'te yazılmış kısa bir ispatı okumak ve genişletmek.

## Ön koşullar

- Düzenli açık kümeler cebiri ve bir kısmi sıralı kümenin tamlaması (@def:fpos-regular-open, @prop:fpos-regular-open-algebra, @thm:fpos-completion).
- Adlar, $\Vdash^*$ bağıntısı ve Boole değerleri (@def:fnam-name, @def:fnam-star, @def:fnam-boolean-value).
- Sayılabilir zincir koşulu ve Cohen teoremi (@prop:cnch-ccc, @thm:cnch-not-ch, @thm:cnch-independence).
- F2'den: türetimler ve sağlamlık (@def:fnd-derivable, @thm:fnd-soundness). F3'ten: ZFC aksiyomları (@def:zfc-zfc) ve ön kümeler (@def:stl-pre-set).
