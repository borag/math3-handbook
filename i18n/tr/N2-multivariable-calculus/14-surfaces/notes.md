---
title: Notlar
source: content/N2-multivariable-calculus/14-surfaces/notes.md
source_hash: "ada923e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Arşimet, MÖ üçüncü yüzyılda *On the Sphere and Cylinder* adlı eserinde kürenin alanını buldu [@heath1897]. Bu alan, bir büyük çemberin sınırladığı diskin alanının dört katıdır ve kürenin çevresindeki silindirin yan yüzünün alanına eşittir. @exr:surf-hat-box, bu bölümün integralleriyle bir ispat verir.

İçine çizilen çokyüzlülerle alanın tanımı, Serret'nin 1868 tarihli analiz dersinde görülür [@serret1868]. Hermann Amandus Schwarz 1880 dolaylarında bu tanımın bozulduğunu @sec:surf-area kısmındaki fenerlerle buldu ve bunu Angelo Genocchi'ye yazdığı bir mektupta anlattı. O sırada Genocchi'nin öğrencisi olan Giuseppe Peano aynı örneği 1882'de kendi başına buldu [@kennedy1980]. Serret'nin tanımını öğretmiş olan Charles Hermite, örneği 1883'te ders notlarının ikinci baskısına koydu. Schwarz kendi anlatımını 1890'da toplu eserlerinde yayımladı [@schwarz1890]. Bu örnek, yalnızca sürekli olan yüzeyler için bir alan tanımı arayışına yol açtı. Bu arayış yirminci yüzyıla kadar tamamlanmadı.

Tek taraflı şerit, çokyüzlülerin hacmi üzerine 1865'te basılan bir incelemede onu anlatan August Ferdinand Möbius'un adını taşır [@mobius1865]. Johann Benedict Listing onu aşağı yukarı aynı zamanda, 1858'de buldu ve Möbius'tan önce, 1862'de yayımladı [@listing1862].

## Buradan nereye

Bölüm 15, akı integralini vektör analizinin iki büyük teoreminde kullanır. Stokes teoremi, bir alanın rotasyonelinin bir yüzeyden geçen akısının, alanın yüzeyin kenarı boyunca eğrisel integraline eşit olduğunu söyler. Gauss teoremi, kapalı bir yüzeyden dışarı çıkan akının, yüzeyin içindeki cisim üzerinde diverjansın üç katlı integraline eşit olduğunu söyler. Bu teorem, @ex:surf-cube-flux ve @ex:surf-inverse-square örneklerindeki 3 ve $4\pi$ sayılarını açıklar. Bölüm 16, $\mathbf{F}(\mathbf{r}) \cdot (\mathbf{r}_u \times \mathbf{r}_v) \, du \, dv$ integrandını bir diferansiyel 2-formun geri çekmesi olarak yazar ve @thm:flux-reparametrization teoremindeki işaret kuralı formların bir özelliği olur. Yönlendirilebilir yüzeyler ve Möbius şeridi topolojide geri döner, yüzeyin alanı da ölçü teorisinde iki boyutlu Hausdorff ölçüsü olarak geri döner.

## Başka kitaplar

[@spivak1965, Bölüm 5], $\mathbb{R}^n$ içindeki manifoldları, onların yönlendirmelerini ve bu bölümdeki yüzey alanını içeren hacim elemanını tanımlar. [@hubbard2015, Bölüm 5], bir manifoldun hacmini parametrizasyonlarla tanımlar ve hacmin parametrizasyona bağlı olmadığını ispatlar. Mathlib'de vektörel çarpım `crossProduct` adıyla ve `⨯₃` gösterimiyle bulunur. @prop:cross-orthogonal önermesindeki olgular `dot_self_cross` ve `cross_dot_cross` adlı sonuçlardır [@mathlib2026]. Mathlib'de Hausdorff ölçüsü vardır ama parametrize bir yüzey üzerinde yüzey integrali henüz yoktur.
