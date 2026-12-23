---
title: "Kapalı alt gruplar ve homojen uzaylar"
source: content/G12-lie-groups/03-closed-subgroups/index.md
source_hash: "52311974"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir simit üzerinde düz bir doğru boyunca yürüyün. Eğim $2/3$ ise sonlu bir süre sonra başlangıç noktasına dönersiniz. Eğim $\sqrt 2$ ise hiçbir zaman geri dönmezsiniz, ama başlangıca tekrar tekrar, istediğiniz kadar yaklaşırsınız. @fig:gsub-opening bu iki yürüyüşü gösterir.

::: figure fig:gsub-opening {fig=g12-gsub-opening width=1.0}
$\mathbb{R}^2/\mathbb{Z}^2$ simidi üzerinde $(0, 0)$'dan geçen iki doğru. Simit, karşılıklı kenarları yapıştırılmış bir kare olarak çizilmiştir. (a) Eğimi $2/3$ olan doğru kapanır. Bu, uzunluğu $\sqrt{13}$ olan bir çemberdir. (b) $0 \le t \le 29$ için eğimi $\sqrt 2$ olan doğru. Sol kenarın işaretli noktalarının yükseklikleri, $n = 5$, $12$ ve $29$ için $1$ modülünde $n\sqrt 2$'dir.
:::

Her iki doğru da simidin bir alt grubudur. Birincisi, simidin içinde bir çemberdir. İkincisi pürüzsüz bir eğridir, ama başlangıcın yakınındaki hiçbir resim onu bir tek eğri olarak göstermez. Bu fark, hangi alt grupların Lie grubunun altmanifoldları olduğunu ve hangi bölüm uzaylarının manifold olduğunu belirler. Ölçüt tek bir koşuldur: alt grup kapalı olmalıdır.

Kısım 3.1 bu iki doğruyu inceler. Kısım 3.2, herhangi bir Lie grubunun kapalı bir alt grubunun bir Lie grubu olduğunu ispatlar, Kısım 3.3 ise kapalı olmayan alt grupları betimler. Kısım 3.4, kapalı bir alt grubun yan kümelerinin kümesini bir manifold yapar. Kısım 3.5'te her yörünge böyle bir manifolddur; çatılar, alt uzaylar ve bayraklar bunun örnekleridir. Bir grup, bölüm uzayı üzerinde bir demettir (Kısım 3.6) ve bir tam dizi bunların temel gruplarını karşılaştırır. Kısım 3.7 bu diziyi $SU(n)$, $U(n)$, $Sp(n)$ ve $SO(n)$ için kullanır. Kısım 3.8 bir matris grubunu kompakt bir grup ile bir vektör uzayına ayırır, Kısım 3.9 ise hesap yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Lie grubunun bir alt grubunun gömülü olup olmadığına karar vermek ve Lie cebirini bulmak;
- $G/H$'nin pürüzsüz yapısını kullanmak ve boyutunu bulmak;
- bir yörüngeyi bölüm uzayı olarak betimlemek ve boyutunu Lie cebirinden bulmak;
- temel grupları ve bileşenleri $H \subseteq G \to G/H$'nin tam dizisiyle hesaplamak;
- denklemlerle verilen bir matris grubunun maksimal kompakt alt grubunu bulmak;
- bir matrisin kutupsal çarpanını, hata için bir sınırla birlikte hesaplamak.

## Ön koşullar

Bölüm 1'den: klasik gruplar, bileşenler ve $\operatorname{Ad}$. Bölüm 2'den: üstel dönüşüm ve Baker-Campbell-Hausdorff formülünün ilk terimleri. G4'ten: Bölüm 12, batırmalar ve dilim haritaları. G5'ten: temel grup. A2'den: Bölüm 9'daki kutupsal ayrışım.
