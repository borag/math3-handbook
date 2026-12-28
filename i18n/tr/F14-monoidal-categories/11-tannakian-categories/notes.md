---
title: Notlar
source: content/F14-monoidal-categories/11-tannakian-categories/notes.md
source_hash: "fe464690"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Saavedra Rivano'nun 1972 tarihli kitabı [@saavedra1972] Tannaka kategorilerinin teorisini kurdu. Deligne ve Milne [@delignemilne1982], @thm:tnag-deligne-milne için, yani kendi Teorem 2.11'leri için doğrudan bir ispat verir. Ayrıca 3.15'te kitaptaki bir tanımın bir koşul daha gerektirdiğini gösterirler: $\operatorname{End}(I)$, $K$ cismi olmalıdır. Deligne'in 1990 tarihli makalesi [@deligne1990] gerbe'ler üzerine genel teoremin ispatını tamamlar ve @thm:tnag-exterior sonucunu ispatlar.

[@delignemilne1982] içinde, @sec:tnag-coalgebra kısmındaki $P_X$ nesnesi, elemanları $X$'in kuvvetlerinin bütün alt nesnelerini koruyan en büyük alt nesnedir. Oradaki Lemma 2.12 bunun, birim dönüşümü içeren en küçük alt nesne olduğunu söyler; biz bundan başlarız.

## Buradan nereye

A11 cildi cebirsel grupları daha çok geometriyle inceler, F10'da ise iniş ve gerbe'ler vardır. Bölüm 12, lif funktörü olmadığında süper vektör uzaylarına giden funktörleri sorar.

## Mathlib

Mathlib'de [@mathlib2026] Hopf cebirleri, evrişim çarpımıyla homomorfizmaların grubu ve `AlgebraicGeometry/Group/Affine.lean` içinde afin grup şemaları vardır. Orada komodül bulamadık; @thm:tnag-coalgebra ya da @thm:tnag-deligne-milne sonucunun hiçbir biçimini de bulamadık.

## Başka kitaplar

[@waterhouse1979], funktörler olarak afin grup şemalarıyla başlar. [@milne2017], afin olması gerekmeyen grup şemalarıyla başlar; Bölüm 3 ve 4'ünde Hopf cebirleri ve komodüller vardır. [@etingof2015], Bölüm 5'te Hopf cebirlerinin geri kurulmasını ele alır.
