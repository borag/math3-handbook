---
title: "Yüklemselliğin ötesi, ana çizgileriyle"
source: content/F13-proof-theory/12-beyond-predicativity/index.md
source_hash: "cb9f4e76"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir söylenti 1 numaralı kişide başlar. $n$ numaralı kişi $2n$ ve $3n + 1$ numaralı kişileri arar. Onlar da aynı kuralla başkalarını arar ve bu böyle sürer. Söylentiyi kimler duyar?

Bir cevap tur tur ilerler. Tur 0'da onu 1 numaralı kişi bilir, tur 1'de 2 ve 4 numaralı kişiler, tur 2'de 7, 8 ve 13 numaralı kişiler duyar. @fig:impd-opening, 30'a kadar onu duyan herkesi gösterir.

::: figure fig:impd-opening {fig=f13-impd-opening width=0.95}
Söylentiyi duyan, 30'a kadar olan kişiler. Her satır bir turdur, her ok bir aramadır. Aşağıya oku olmayan bir kişi yalnızca 30'un üstündeki kişileri arar.
:::

Öbür cevap turlara gerek duymaz. Bir topluluk 1'i ve her $n$ üyesiyle birlikte $2n$ ile $3n + 1$'i de içeriyorsa ona *kapalı* diyelim. Söylentiyi duyan insanlar en küçük kapalı topluluğu oluşturur. Bu, kısa ve kesindir. Ama *bütün* kapalı topluluklardan söz eder ve onlardan biri tanımlamak istediğimiz topluluktur. Bölüm 11'de böyle bir tanıma izin yoktu.

Şimdi buna bir kez izin veriyoruz. Peano aritmetiğini alıyor ve bu türden her kural için, o kural altında kapalı olan en küçük küme için bir işaret ekliyoruz. Bu teorinin ordinali $\Gamma_0$'dan büyüktür. Ona ad vermek için, ulaşılamayacak kadar büyük bir $\Omega$ ordinali alır, onunla adlar kurar ve bir $\psi$ fonksiyonunun bu adları küçük ordinallerin adlarına dönüştürmesini sağlarız.

Bu bölüm konuyu ana çizgileriyle anlatır. Teorinin daha küçük her ordinale ulaştığı eksiksiz ispatlanır. Daha ileri gitmediği ise ispatın fikri ve kaynağıyla birlikte ifade edilir.

@sec:impd-opening ve @sec:impd-inductive, $\mathsf{ID}_1$ teorisine götürür. @sec:impd-collapsing $\psi$'yi tanımlar, @sec:impd-notation adları sonlu yapar. @sec:impd-upper üst sınır, @sec:impd-lower alt sınır hakkındadır. @sec:impd-pi11 daha güçlü bir teoriye bakar, @sec:impd-table bu kitabın teorilerini tek bir çizgiye koyar, programlar ise @sec:impd-computing kısmındadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- tümevarımsal bir tanımın aşamalarını bulmak ve onun üzerinde tümevarımla bir şey ispatlamak;
- $\psi$'nin değerlerini hesaplamak ve $\Omega$ ve $\psi$ içeren iki gösterimi karşılaştırmak;
- Bölüm 4'ün kesme elemesinin bir en küçük sabit nokta için neden işlemediğini ve onun yerini neyin aldığını açıklamak;
- $\mathsf{ID}_1$ içinde, Bachmann-Howard ordinalinin altında sonlu ötesi tümevarımı ispatlamak;
- bir ordinal çözümlemesinin bir teori hakkında ne söylediğini ve ne söylemediğini anlatmak.

## Ön koşullar

Bölüm 4'ün alt sınırına, Gentzen sıçramasıyla birlikte (@lem:gent-jump, @thm:gent-lower), ve Bölüm 11'in @sec:pdic-veblen ve @sec:pdic-codes kısımlarına ihtiyacınız var. F3'ten Cantor normal biçimine (@thm:oar-cantor-normal-form) ve ilk sayılamaz ordinale ihtiyacınız var. @sec:impd-upper, @sec:gent-omega-rule kısmındaki sonsuz dallı türetimleri, @sec:impd-pi11 ise @sec:soar-five kısmındaki teorileri kullanır.
