---
title: Notlar
source: content/D14-computational-complexity/01-time-hierarchy/notes.md
source_hash: "8bc1f34f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bu alanı J. Hartmanis ve R. E. Stearns 1965 tarihli bir makaleyle kurdu [@hartmanis1965]. Makale zaman sınıflarını tanımlar, doğrusal hızlanma teoremini ispatlar ve bir ilk hiyerarşi teoremi verir; bu teoremde büyük sınır, küçük sınırın karesi mertebesindedir. Aynı yıl F. C. Hennie, tek şeritli makinelerin bazı basit kümeler için $n^2$ mertebesinde zamana ihtiyaç duyduğunu ispatladı [@hennie1965]. Hennie ve Stearns'ün 1966 tarihli simülasyonu kareyi bir logaritmaya indirdi [@henniestearns1966]. A. Cobham 1965'te, polinom zamanda hesaplanabilen fonksiyonların sınıfını incelemeyi önerdi [@cobham1965].

M. Blum bütün maliyet ölçülerini iki aksiyomla aynı anda ele aldı ve hızlanma teoremini bu çerçevede ispatladı [@blum1967].

Nondeterministik zaman hiyerarşisinin birkaç ispatı vardır. S. A. Cook, $\mathrm{NTIME}(n^a) \neq \mathrm{NTIME}(n^b)$ olduğunu $1 \leq a < b$ için dolgu ile ispatladı [@cook1973a]. J. I. Seiferas, M. J. Fischer ve A. R. Meyer genel teoremi buldu [@seiferas1978], S. Žák da bu teoremin gecikmeli bir köşegenle kısa bir ispatını verdi [@zak1983]. Bu bölümdeki, bir seçim ağacı kullanan ispat, L. Fortnow ve R. Santhanam'ın 2011 tarihli makalesindendir [@fortnowsanthanam2011].

## Buradan nereye

Bölüm 2 ve 6 habersiz makineleri kullanır, Bölüm 3 bellek için bir hiyerarşi teoremi ispatlar, Bölüm 9 ise kâhinleri ekler. Bölüm 11, devreler için alt sınırlar ispatlamak üzere nondeterministik zaman hiyerarşisini kullanır.

24 Aralık 2026'da, @thm:tihi-hennie-stearns içindeki logaritmanın gerekli olup olmadığı çözülmemiş bir soruydu. Yalnızca sabit bir çarpan kaybeden bir evrensel makine, daha ince bir hiyerarşi teoremi verirdi.

## Başka kitaplar

[@arora2009, Bölüm 1 ve 3] bölgeli evrensel makineyi ve hiyerarşi teoremlerini içerir. [@sipser2013, Bölüm 9] hiyerarşi teoremlerini tek şeritli makineler için, yavaş yavaş ve birçok örnekle ispatlar. [@fortnow2009] derlemesi, $\mathrm{P}$ ve $\mathrm{NP}$ sorusunun ilk kırk yılını anlatır.
