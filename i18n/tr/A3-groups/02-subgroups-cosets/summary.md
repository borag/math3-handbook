---
title: Özet
source: content/A3-groups/02-subgroups-cosets/summary.md
source_hash: "535edf77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Alt grup, bir grubun aynı işlemle kendisi de grup olan bir alt kümesidir (@def:cos-subgroup). Boş olmayan bir $H$ alt kümesi, ancak ve ancak $H$ içindeki her $a$, $b$ için $ab^{-1} \in H$ ise bir alt gruptur. Çarpımlar altında kapalı, sonlu ve boş olmayan bir alt küme bir alt gruptur ve alt grupların kesişimi bir alt gruptur.
- Bir $S$ kümesinin ürettiği $\langle S \rangle$ alt grubu, $S$'yi içeren en küçük alt gruptur. Bu alt grup, $S$'nin elemanlarının ve terslerinin kelimelerinden oluşan kümedir. Tek bir eleman bir grubu üretiyorsa grup devirlidir. $\langle g \rangle$ grubunun mertebesi $g$'nin mertebesidir.
- $\mathbb{Z}$'nin her alt grubu bir $n \geq 0$ için $n\mathbb{Z}$'dir. Mertebesi $n$ olan bir devirli grubun, $n$'yi bölen her $d$ için mertebesi $d$ olan tek bir alt grubu ve $\varphi(n)$ tane üreteci vardır.
- Bir Cayley çizgesi, bir üreteç kümesinden bir grubu çizer: her eleman için bir nokta ve her $s$ üreteci için $g$'den $gs$'ye bir ok. Çizge, ancak ve ancak küme grubu üretiyorsa bağlantılıdır. $Q_8$ kuaterniyon grubunun mertebesi 8'dir ve $D_4$'e izomorf değildir.
- Bir $H$ alt grubunun $gH$ sol yan kümeleri $G$'nin bir bölüntüsünü oluşturur ve her birinin $|H|$ elemanı vardır. Sol ve sağ yan kümeler, $S_3$ içindeki $\langle (1\ 2) \rangle$ örneğindeki gibi farklı olabilir. $[G : H]$ indeksi, sol yan kümelerin sayısıdır.
- Lagrange teoremi: sonlu bir $G$ grubu için $|G| = [G : H] \cdot |H|$ (@thm:cos-lagrange). Bu yüzden her elemanın mertebesi $|G|$'yi böler, $g^{|G|} = e$ olur, asal mertebeli bir grup devirlidir ve Fermat ile Euler teoremleri çıkar.
- Karşıtı geçerli değildir: $A_4$'ün mertebesi 12'dir ve mertebesi 6 olan bir alt grubu yoktur (@prop:cos-a4-no-six). İndeks çarpımsaldır: $[G : K] = [G : H] \cdot [H : K]$.
- Bir grubun alt grupları, kapsama ile sıralandığında alt grup kafesini oluşturur ve @alg:cos-all-subgroups bunu hesaplar. Sonlu alt gruplar için $|HK| = |H| \, |K|/|H \cap K|$ olur ve $HK$ bir alt grup olmak zorunda değildir.
- Bir vektör uzayının alt uzayı, toplamsal grubunun bir alt grubudur ve yan kümeleri A2'deki $v + W$ yan kümeleridir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\langle S \rangle$ | bir $S$ kümesinin ürettiği alt grup | @sec:cos-cyclic |
| $n\mathbb{Z}$ | $n$'nin katları, tam sayıların bir alt grubu | @sec:cos-cyclic |
| $Q_8$ | mertebesi 8 olan kuaterniyon grubu | @sec:cos-cayley-graphs |
| $gH$ | $H$'nin $g$'den geçen sol yan kümesi | @sec:cos-cosets |
| $Hg$ | $H$'nin $g$'den geçen sağ yan kümesi | @sec:cos-cosets |
| $[G : H]$ | $H$ alt grubunun $G$ içindeki indeksi | @sec:cos-cosets |
| $A_4$ | düzgün bir dörtyüzlünün on iki dönmesi, köşelerinin permütasyonları olarak | @sec:cos-converse |
| $HK$ | iki alt grubun hk çarpımları kümesi | @sec:cos-lattice |
