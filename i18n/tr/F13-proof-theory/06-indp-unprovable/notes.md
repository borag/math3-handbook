---
title: Notlar
source: content/F13-proof-theory/06-indp-unprovable/notes.md
source_hash: "8e9e1013"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

R. L. Goodstein teoremini 1944'te yayımladı [@goodstein1944]. Makale, Gentzen'in $\mathsf{PA}$'nın tutarlı olduğuna ilişkin ispatının incelenmesinden doğdu ve M. Rathjen, J. von Plato'nun bulduğu mektuplardan makalenin hikâyesini anlattı [@rathjen2015]. Goodstein onu 1942'de “A note on Gentzen's theorem” başlığıyla A. Church'e gönderdi. Hakem P. Bernays'ti. İlk sürüm, azalan ordinal dizileri hakkında belirli bir ifadenin sayılar teorisinde ispatı olmadığını iddia ediyordu. Bernays, bu ifadenin *bütün* azalan dizilerden söz ettiğini, bu yüzden sayılar teorisinin dilinde yazılmasının bile olanaksız olduğunu belirtti. Goodstein iddiayı çıkardı ve başlığı değiştirdi. Dizileri bizimkilerden daha geneldi: @exr:indp-other-bases alıştırmasındaki gibi, tabanlar istenen biçimde yükselebilir.

Böylece uzun süre olağan matematikten ispatlanamayan bir ifade örneği yoktu. Gödel'in cümleleri ispatlarla ilgilidir. İlk örneği 1977'de J. Paris ve L. Harrington, bugün adlarını taşıyan ilkeyle verdi [@paris1977]. İspatları tutarlılıktan geçer: ilke $\mathsf{PA}$ içinde, $\mathsf{PA}$'nın ispatlamadığı $\mathrm{Con}_{\mathsf{PA}}$ cümlesini gerektirir. 1981'de J. Ketonen ve R. Solovay, ilkenin $N$ sayılarını $F_\alpha$ fonksiyonlarıyla karşılaştırdı ve ne kadar hızlı büyüdüklerini buldu [@ketonen1981]. Ordinallerin ilk farklarıyla boyama fikri bu çalışmaya aittir. M. Loebl ve J. Nešetřil 1992'de kısa bir ispat verdi [@loebl1992]. @sec:indp-paris-harrington kısmındaki biçim, azalan dizisini Goodstein'dan alır ve onu katsayılarla ölçer. Bu, son saymayı kısaltır; elde edilen sınırların en iyisi olduğunu iddia etmiyoruz.

L. Kirby ve J. Paris 1982'de Goodstein'a döndü [@kirby1982]. Aritmetiğin modelleriyle, $\mathsf{PA}$'nın onun teoremini daha $2, 3, 4, \dots$ tabanları için bile ispatlamadığını gösterdiler ve hidrayı ortaya koydular. Bir yıl sonra E. A. Cichon, Hardy hiyerarşisi üzerinden doğrudan yolu buldu [@cichon1983] ve @thm:indp-cichon onun gözlemidir. Rathjen, Goodstein'ın kendisinin 1944'te ne kadar yakın olduğunu gösterir: o zamanın araçlarıyla azalan bir dizi, bir Goodstein dizisi olana kadar yavaşlatılabilir [@rathjen2015].

H. Friedman, Kruskal teoreminin sonlu biçimini buldu. S. Simpson 1985'te ispatları yazdı [@simpson1985]. O makaleyi okumadık. @thm:indp-friedman içindeki $k + i$ sınırı ve $\mathsf{ATR}_0$ teorisi, G. Lee'nin daha sonraki bir makalesinin Teorem 2.6'sından alınmıştır [@lee2014]. Bu makalede aynı gömme kavramı vardır ve kaynak olarak Friedman ve R. Smith anılır. A. Weiermann 2003'te, R. Otter, J. Matoušek ve M. Loebl'ın ağaçların sayısı ve gömmeleri hakkındaki sonuçlarıyla, kesin sınırları aramaya başladı [@weiermann2003].

## Başka gelenekler

Goodstein dizisi bazen 2 tabanıyla ve 0 indisiyle, bazen 1 indisiyle başlar ve bazı kitaplar tabanları değil, adımları sayar. Bu yüzden @thm:indp-cichon teoreminin formülü kitaptan kitaba farklı görünür. $\omega$'nın temel dizisi $\omega[n] = n$ ise $\omega^{\eta + 1}$'den bir adım $b + 1$ değil, $b$ terim verir ve Hardy fonksiyonunun argümanı bir kaydırılmalıdır. Bazı metinlerde hidra, çocukların bir sırası olmayan bir düğümler kümesidir. Bütün stratejiler hakkındaki teoremlerimiz için bu bir fark yaratmaz.

$[n, N] \to_* (m)^k_c$ yazımındaki yıldız kaynaklarda yaygındır. Yıldız olmadan ok, sonlu Ramsey teoremidir.

Mathlib'de de bir hidra vardır. `Relation.CutExpand`, bir çoklu kümenin bir elemanının yerine sonlu sayıda daha küçük eleman konan bağıntıdır ve `WellFounded.cutExpand`, elemanların bağıntısı iyi kurulmuşsa bunun da iyi kurulmuş olduğunu söyler. Bu, Bölüm 3'ün @thm:onot-multiset teoremidir. Yüksekliği 2 olan hidraları doğrudan, daha büyük yükseklikleri ise tekrar tekrar uygulanarak kapsar.

## Buradan nereye

Bölüm 8, $\mathsf{PA}$'yı düzeylere ayırır ve her düzeyin hızlı büyüyen hiyerarşide kendine ait bir parçası vardır. O zaman bu bölümün sorusu her düzey için sorulabilir. Bölüm 10'da, $\mathsf{ATR}_0$ gibi, sayı kümelerinden söz eden teoriler vardır. Sonsuz Ramsey teoremi orada bir cümle olarak yazılabilir. Kısım 11.8, Kruskal teoremini ispatlar ve ağaç gömmelerini $\varepsilon_0$'dan büyük ordinallerle karşılaştırır. Yıldızsız Ramsey teoremi için sayılar, planlanan D17 cildine, Ramsey Teorisi'ne aittir.

## Başka kitaplar

Schwichtenberg ve Wainer'in kitabının Bölüm 4'ünde [@schwichtenbergwainer2012], hiyerarşilerin kendilerine özgü biçimiyle, Goodstein dizileri ve Paris-Harrington ilkesi vardır. Graham, Rothschild ve Spencer'ın kitabı [@graham1990], Ramsey teoremi ve sınırları için standart metindir. Rathjen'in makalesi [@rathjen2015] kısadır ve bu bölümden sonra okunabilir.
