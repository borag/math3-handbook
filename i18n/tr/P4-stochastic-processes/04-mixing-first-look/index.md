---
title: "Karışmaya ilk bakış"
source: content/P4-stochastic-processes/04-mixing-first-look/index.md
source_hash: "6acf23e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

52 kartlık yeni bir deste kusursuz bir sıradadır. Tek bir iki desteli karma onu rastgele olmaktan uzak bırakır, birkaç yüz karmadan sonra ise hiç kimse desteyi rastgele bir desteden ayırt edemez. Bir kart oyuncusunun ihtiyaç duyduğu karma sayısı arada bir yerdedir. P1'deki yakınsama teoremi, sonlu bir zincirin dağılımının durağan dağılımına geometrik bir hızla yakınsadığını söyler, ama bu sayıyı vermez. Bu bölüm böyle sayıları, bir iskambil destesi ve programların çalıştırdığı zincirler için, bulur.

Bölümün iki tür aracı vardır (@fig:mixt-map). Bir bağlaşım ya da bir güçlü durağanlık zamanı, kurduğumuz rastgele bir zamandır ve onun kuyruk olasılığı, durağanlığa uzaklığı sınırlar. Spektral aralık ve iletkenlik, geçiş matrisinden okuduğumuz sayılardır. Karışma zamanını iki yandan sınırlarlar ve küçük bir iletkenlik bir zincirin yavaş olduğunu ispatlar.

::: figure fig:mixt-map {fig=p4-mixt-map width=1.0}
Bölümün tek diyagramda özeti. Her satırda bir araç, onun verdiği sınır ve bölümün onu kullandığı zincirler vardır. Mavi araçlar rastgele zamanlardır, turuncu araçlar geçiş matrisinin sayılarıdır. Cheeger eşitsizliği son ikisini birbirine bağlar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir zincirin karışma zamanını tanımlamak ve onu küçük bir zincir için hesaplamak;
- karışma zamanını bir bağlaşımla sınırlamak;
- rastgele bir zamanın güçlü durağanlık zamanı olduğunu ispatlamak ve karışma zamanını onun kuyruk olasılığıyla sınırlamak;
- 52 kartlık bir desteyi kaç iki desteli karmanın, hangi anlamda karıştırdığını söylemek;
- tersinir bir zincirin gevşeme zamanını bulmak ve onu karışma zamanı için sınırlara çevirmek;
- bir darboğazı tanımak ve onunla bir zincirin yavaş karıştığını ispatlamak.

## Ön koşullar

P1'den [[total-variation-distance|toplam varyasyon uzaklığına]], [[coupling|bağlaşımlara]], bağlaşım eşitsizliğine, [[reversible-chain|tersinir zincirlere]] ve sonlu zincirler için yakınsama teoremine (Bölüm 12) ihtiyacınız var. P3'ten [[filtration|filtrasyonlara]] ve [[stopping-time|durma zamanlarına]] (Bölüm 10) ihtiyacınız var. A1'den simetrik matrisler için spektral teoreme ve [[rayleigh-quotient|Rayleigh bölümüne]] (Bölüm 12) ihtiyacınız var. Bu ciltteki Bölüm 2'den $\mathbb{P}_x$ dağılımlarına ve ulaşma zamanlarına ihtiyacınız var.
