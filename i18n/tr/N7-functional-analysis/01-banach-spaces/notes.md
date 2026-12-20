---
title: Notlar
source: content/N7-functional-analysis/01-banach-spaces/notes.md
source_hash: "fdc80d48"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Maurice Fréchet'nin 1906 tarihli tezi, soyut bir küme üzerinde bir uzaklığı özellikleriyle tanımladı ve bu tür uzaklıklara sahip fonksiyon uzaylarını inceledi [@frechet1906]. Frigyes Riesz, 1910'da $L^p$ uzaylarını tanıttı [@riesz1910].

Stefan Banach'ın 1922 tarihli tezi, tam bir normlu uzayın aksiyomlarını başlangıç noktası olarak aldı [@banach1922]. Hans Hahn ve Norbert Wiener, aynı sıralarda benzer tanımlar verdi [@pietsch2007]. Banach'ın 1932 tarihli kitabı [@banach1932], bu bölümdeki dizi uzaylarını ve fonksiyon uzaylarını bir araya topladı. Kitap, ayrılabilir her Banach uzayının bir tabanı olup olmadığını ve hangi uzayların izomorf olduğunu sordu.

Juliusz Schauder 1927'de tabanları tanımladı ve @sec:bsp-bases içindeki şapkaların $C[0, 1]$ için bir taban oluşturduğunu gösterdi [@schauder1927]. James Clarkson 1936'da düzgün dışbükey uzayları tanımladı ve $L^p$ için eşitsizliklerini ispatladı [@clarkson1936]. Pascual Jordan ve John von Neumann 1935'te, bir normun ancak ve ancak paralelkenar kuralını sağlıyorsa bir iç çarpımdan geldiğini ispatladı [@jordanvonneumann1935]; Bölüm 2 bunu kullanır. Per Enflo 1973'te yaklaşım özelliği olmayan, dolayısıyla tabanı da olmayan ayrılabilir bir Banach uzayı kurdu [@enflo1973]. Pietsch'in kitabı bütün hikâyeyi anlatır [@pietsch2007].

## Buradan nereye

Bölüm 2, normu bir iç çarpımdan gelen uzayları inceler. Orada @thm:bsp-nearest-point, izdüşüm teoremine dönüşür. Bölüm 3, bu bölümdeki uzaylar arasındaki sınırlı operatörleri ve bunların dual uzaylarını inceler. Bölüm 4, doğrusal fonksiyonelleri Hahn-Banach teoremiyle genişletir. Bölüm 5, Baire kategori teoremini Banach uzaylarına uygular ve Kısım 5.6 tümlenmiş alt uzaylara geri döner. Kısım 7.7 uç noktaları inceler ve $c_0$ uzayının bir dual uzaya izometrik olmadığını gösterir.

## Başka kitaplar

[@folland1999, Bölüm 5], normlu uzaylara ve sınırlı operatörlere kısa bir giriştir. [@brezis2011, Bölüm 3 ve 4], $L^p$ uzayının düzgün dışbükeyliğini ispatlar ve bunu yansımalılık için kullanır. [@albiackalton2016, Bölüm 1 ve 2], Schauder tabanlarını, sonra da $c_0$ ve $\ell^p$ uzaylarını tabanları üzerinden inceler.

Mathlib'de [@mathlib2026] $\ell^p$ uzayı `lp` ile gösterilir ve `lp.completeSpace` ile tamdır. $c_0$ ise $\mathbb{N}$ üzerindeki `ZeroAtInftyContinuousMap` uzayıdır. Bölüm normu `Submodule.Quotient.normedAddCommGroup` ile verilir. Bir sınıfın normu için `quotient_norm_mk_eq` kullanılır ve `Submodule.Quotient.completeSpace`, @thm:bsp-quotient-banach sonucunu verir. Tamlama `UniformSpace.Completion` ile verilir ve `NormedSpace` örneğine sahiptir. Kesin ve düzgün dışbükey uzaylar `StrictConvexSpace` ve `UniformConvexSpace` ile, tümlenmiş alt uzaylar `Submodule.ClosedComplemented` ile, Schauder tabanları `SchauderBasis` ile, izomorfizmalar ise `ContinuousLinearEquiv` ile gösterilir. Mathlib'de henüz bir Faber-Schauder sistemi yoktur.
