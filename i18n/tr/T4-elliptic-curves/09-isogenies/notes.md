---
title: Notlar
source: content/T4-elliptic-curves/09-isogenies/notes.md
source_hash: "fc45e174"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hasse, sınırını 1936'da eğrinin endomorfizma halkası aracılığıyla ispatladı [@hasse1936]. Kısım 9.4, onun yönteminin modern bir kılıkta anlatımıdır. Deuring, endomorfizma halkalarını 1941'de sınıflandırdı [@deuring1941].

Weil, eşleşmesini 1940'larda, sonlu cisimler üzerindeki eğriler için Riemann hipotezini ispatlarken tanımladı. Miller algoritması 1986 tarihlidir ve 2004'te yayımlandı [@miller2004]. Vélu, formüllerini 1971 tarihli kısa bir notta yayımladı [@velu1971]. Tate 1966'da şunu ispatladı: $\mathbb{F}_q$ üzerinde izojeniler, $\mathbb{Z}_\ell$ ile tensörlendiğinde, Tate modüllerinin Frobenius ile değişmeli olan dönüşümleridir [@tate1966]. Bu yüzden $\mathbb{F}_q$ üzerindeki iki eğri, ancak ve ancak nokta sayıları aynı ise $\mathbb{F}_q$ üzerinde izojendir. Bu, @exr:isog-isogenous-count alıştırmasının karşıtıdır.

## Başka kitaplar

[@silverman2009, Bölüm III] bu bölümü daha derinlemesine ele alır. Atıf yaptığımız ispatlar orada vardır. [@washington2008, Bölüm 11 ve 12] Weil eşleşmesini ve Vélu formüllerini çok sayıda örnekle hesaplar.

## Bağlantılar

Bölüm 4, zayıf Mordell teoremi (@thm:mord-weak) için @prop:mord-two-isogeny önermesindeki 2-izojeniyi kullandı. Bölüm 6, @prop:ecff-degree önermesindeki olguları Hasse sınırı için ispatsız kabul etti. Kısım 9.4 bunları, dual ve $c_\phi$ hakkında atıf yapılan olgulardan ispatlar. A5, Bölüm 12, @prop:isog-galois-gl2 önermesinde kullanılan Krull topolojisini ve siklotomik karakteri tanımladı. A6, Bölüm 1, bir modülün, son kısımda kullanılan endomorfizma halkasını verir.

## Buradan nereye

Bölüm 10, endomorfizma halkası sanal kuadratik bir cisimde bir düzen olan eğrileri, yani karmaşık çarpımlı eğrileri inceler. Serre'in açık görüntü teoremi şunu söyler: $\mathbb{Q}$ üzerinde karmaşık çarpımı olmayan bir eğri için, sonlu sayıda $\ell$ dışında her $\ell$ için $\rho_\ell$ örtendir. $\#E(\mathbb{F}_q) = \det(I - \varphi_\ell)$ formülü, sonlu cisimler üzerindeki varyeteler için Weil sanılarının modelidir [@weil1949]; Tate modülünün yerini étale kohomoloji alır. T10, sonlu cisimler üzerindeki Jacobiyenler için Tate'in izojeni teoremini ispatlar ve T12, $\rho_\ell$ temsillerini genel olarak inceler. Kısım 9.3'tekiler gibi, süpertekil eğriler üzerine kurulmuş çizgeler izojeni tabanlı kriptografinin temelinde yer alır. C9 bu kriptografiyi eşleşme tabanlı şemalarla birlikte ele alır.
