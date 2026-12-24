---
title: Güvenlik tanımları ve indirgemeler
source: content/C9-cryptography/01-security-definitions/index.md
source_hash: "17ea5073"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir mesajı kimsenin okuyamayacağından nasıl emin olabilirsiniz? Bir metnin her harfini, gizli bir alfabeye göre başka bir harfle değiştirin. $26! \approx 2^{88.4}$ alfabe vardır ve her saniye bunların $10^{18}$ tanesini deneyen bir makineye on iki yıldan fazla süre gerekir. Ama @fig:secd-letters ile gösterildiği gibi, metnin harf sayıları başka bir sırayla varlığını korur. Harfleri sayan kişi mesajı bir saat içinde okur. Anahtar sayısının büyük olması hiçbir şeyi ispatlamaz.

::: figure fig:secd-letters {fig=c9-secd-letters width=1.0}
A'dan Z'ye harf sayıları: (a) 541 harflik bir metin, (b) aynı metnin bir yerine koyma şifresi altındaki hâli ve (c) aynı metnin tek kullanımlık anahtar altındaki hâli. Kesikli çizgi ortalama sayıdır. Sayılar, @sec:secd-opening kısmındaki çakışma indeksleridir. Yerine koyma, sütunların yerini değiştirir ve yüksekliklerini korur. Tek kullanımlık anahtar hepsini neredeyse eşit yapar.
:::

Bu bölüm, kitap bir şifre kurmadan önce güvenliğin ne demek olduğunu söyler. Bir tanım bir saldırganı, onun ne gördüğünü ve ne zaman kazandığını belirtir. Shannon'ın tanımı her saldırganı durdurur ama mesaj kadar uzun bir anahtar gerektirir. Bu yüzden saldırganın süresini sınırlar ve güvenliği, avantajın küçük olduğu bir oyuna dönüştürürüz. O zaman bir güvenlik ispatı mümkün olur: oyunu kazanan, zor bir problemi de çözer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir şifreyi üç algoritmasıyla betimlemek ve kaydırma, yerine koyma ve Vigenère şifrelerini harf sayılarıyla kırmak;
- tek kullanımlık anahtarın mükemmel gizli olduğunu ispatlamak ve bu şifrenin anahtarlarının sayısı için Shannon sınırını ispatlamak;
- bir güvenlik tanımını oyun olarak yazmak ve bir saldırganın avantajını hesaplamak;
- iki dağılım arasındaki en iyi avantajı bir toplam varyasyon uzaklığı olarak hesaplamak ve bir avantajı hibrit argümanla parçalara ayırmak;
- bir fonksiyonun ihmal edilebilir olup olmadığına karar vermek ve hesaplamalı ayırt edilemezliği kullanmak;
- bir saldırganı, kesin maliyeti ve kaybıyla birlikte, başka bir problemin çözücüsüne dönüştürmek;
- küçük bir avantajı çoğunluk oyuyla kesinliğe yakın bir düzeye yükseltmek ve bunun kaç çalıştırma gerektirdiğini söylemek.

## Ön koşullar

P1'den [[conditional-probability|koşullu olasılık]] (@def:conditional-probability), toplam olasılık kuralı (@thm:total-probability), Bayes kuralı (@thm:bayes) ve [[independent-random-variables|bağımsız rastgele değişkenler]] gerekir. Ayrıca birleşim sınırı (@thm:union-bound), Hoeffding eşitsizliği (@thm:hoeffding) ve [[total-variation-distance|toplam varyasyon uzaklığı]] (@def:total-variation, @prop:markov-tv-formula) gerekir. A3'ten [[group|grup]] tanımı gerekir. D1'den bir algoritmanın [[running-time|çalışma süresi]] (@def:running-time) ve [[big-o-notation|büyük O]] (@def:big-o) gerekir. Bu ciltte $\Pr$, P1'in $\mathbb{P}$ ile yazdığı olasılıktır; $\Delta$ ise P1'in $d_{TV}$ ile yazdığı uzaklıktır.
