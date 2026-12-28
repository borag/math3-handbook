---
title: Tannaka kategorileri ve afin grup şemalarının geri kurulması
source: content/F14-monoidal-categories/11-tannakian-categories/index.md
source_hash: "b74056fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir grup, temsillerinden ve onların tensör çarpımlarından yeniden bulunabilir. Birçok kategori bir grubun temsillerine benzer ama sonlu bir gruptan gelmez: dereceli uzaylar, nilpotent bir dönüşümü olan uzaylar, $\operatorname{SL}_2$'nin temsilleri. Bunların arkasında her zaman bir grup var mıdır ve bu ne tür bir gruptur?

::: figure fig:tnag-functor {fig=f14-tnag-functor width=0.95}
$\operatorname{SL}_2$ grubu, her cebir için bir grup veren bir tek kuraldır. Burada $\mathbb{F}_2$ cismi üzerindeki üç cebirde hesaplanır: $\mathbb{F}_2$'de, $\mathbb{F}_4$ cisminde ve $e^2 = 0$ olan $\mathbb{F}_2[e]$'de. Bir cebir homomorfizması bir grup homomorfizması verir.
:::

Geniş bir kategori sınıfı için cevap evettir. O zaman grup, bir tek eleman kümesi değildir. @fig:tnag-functor içindeki gibi, her değişmeli cebir için bir grup veren bir kuraldır. Kural bir tek değişmeli Hopf cebirinde, grup üzerindeki fonksiyonların cebirinde saklıdır.

Ana teorem şunu söyler: tensör çarpımı, simetrisi ve dualleri olan bir Abel kategorisi ve sonlu boyutlu uzaylara giden, bunların hepsini koruyan bir funktör alın. O zaman kategori, böyle bir grubun temsillerinin kategorisidir ve grup, funktörün simetrilerinin grubudur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir afin grup şemasından onun Hopf cebirine ve geri geçmek;
- bir temsili bir komodül olarak yazmak ve sadık olup olmadığına karar vermek;
- uzaylara giden, iki yandan tam ve sadık bir funktörü olan bir kategorinin kocebirini hesaplamak;
- ana teoremi ispatlamak ve hangi varsayımın grubun hangi parçasını verdiğini söylemek;
- $\mathbb{R}$ üzerinde olan, $\mathbb{C}$ üzerinde bir lif funktörü bulunan ama $\mathbb{R}$ üzerinde hiçbir lif funktörü bulunmayan bir kategori vermek.

## Ön koşullar

Bu ciltten kocebirlere ve Hopf cebirlerine (@def:hpfm-hopf-algebra, @thm:hpfm-antipode), duallere ve rijit kategorilere (@thm:rgpv-transformation-iso, @lem:rgpv-generator) ve komodüllere (@def:rphf-comodule, @thm:rphf-finiteness) ihtiyacınız var. Bölüm 10 sonlu gruplar durumunu ele alır ve buradaki hiçbir ispat onu kullanmaz. F6'dan Yoneda lemmasına (@thm:yon-lemma) ve Abel kategorilerine, A2'den Jordan-Chevalley ayrışımına (@thm:minp-jordan-chevalley) ihtiyacınız var. Cebirsel geometri kullanmayız.
