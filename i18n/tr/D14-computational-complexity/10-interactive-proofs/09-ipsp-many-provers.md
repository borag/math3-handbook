---
title: Birden fazla ispatlayıcı
source: content/D14-computational-complexity/10-interactive-proofs/09-ipsp-many-provers.md
source_hash: "abfdbff6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki odada iki şüpheli

Ayrı odalardaki iki şüphelinin ikisi de yalan söyleyebilir, ama öbürüne ne sorulduğunu bilmeden aynı biçimde yalan söylemek zordur. Bir **çok ispatlayıcılı etkileşimli ispat**ta (multi-prover interactive proof) polinom zamanda bir doğrulayıcı iki ya da daha fazla ispatlayıcıya sorular gönderir. İspatlayıcılar önceden bir strateji üzerinde anlaşabilir, ama konuşma sırasında hiçbir ispatlayıcı bir başkasının mesajlarını görmez. Tamlık ve sağlamlık @def:ipsp-class içindeki gibidir. Bu sınıf $\mathrm{MIP}$'dir. Bu modeli M. Ben-Or, S. Goldwasser, J. Kilian ve A. Wigderson tanımladı [@benor1988].

Bir ispatlayıcının sonraki cevapları önceki bütün sorulara bağlı olabilir. İkinci bir ispatlayıcıya önceki sorulardan biri yeniden sorulabilir ve o, birinci ispatlayıcının bu soruyu hangi bağlamda gördüğünü bilmez. Demek ki birincisi, önceden sabitlenmiş bir fonksiyona bağlı kalmak zorundadır.

::: theorem thm:ipsp-mip (Babai, Fortnow, Lund, yalnızca ifade) {lean="none: stated without proof; Mathlib has no interactive proofs"}
$\mathrm{MIP} = \mathrm{NEXP}$.
:::

İspat [@babaifortnowlund1991] kaynağındadır. @sec:ipsp-sum-check kısmının tekniğini kullanır.

## Başka bir bilgisayarın işi için ispatlar

@sec:ipsp-shamir kısmında ispatlayıcı üstel büyüklükte iş yapar. Pratik bir kullanım için onun da polinom zamanı, doğrulayıcının ise çok daha az zamanı olmalıdır.

::: theorem thm:ipsp-delegation (Goldwasser, Kalai, Rothblum, yalnızca ifade) {lean="none: stated without proof; Mathlib has no uniform circuits"}
Bir kümeye, logaritmik alanda bir makinenin yazdığı, polinom büyüklükte ve $d(n)$ derinliğinde Boole devreleri karar versin. O zaman kümenin, ispatlayıcının polinom zaman kullandığı ve doğrulayıcının $n$ çarpı $d(n)$ ve $\log n$'nin bir polinomu kadar adım attığı, açık paralı bir etkileşimli ispatı vardır.
:::

Teorem [@goldwasserkalairothblum2015] kaynağındadır. Doğrulayıcı devrede katman katman ilerler ve bir toplam denetimi, bir katman hakkındaki bir iddiayı alttaki katman hakkındaki bir iddiaya indirger.

## Bir kuantum durumu paylaşan ispatlayıcılar

İspatlayıcılar, Bölüm 8'deki gibi, dolanık bir durum paylaşıyorsa yine mesaj gönderemezler, ama cevapları hiçbir ortak planın sağlayamayacağı biçimlerde uyuşabilir. Böyle ispatlayıcıların sınıfı $\mathrm{MIP}^*$'dır. 2021'de Z. Ji, A. Natarajan, T. Vidick, J. Wright ve H. Yuen, $\mathrm{MIP}^* = \mathrm{RE}$ önermesini yayımladı; burada $\mathrm{RE}$, hesaplanabilir sayılabilir kümelerin sınıfıdır [@jinatarajan2021]. Aynı yerdeki bir editör notu, makalenin o sırada hâlâ hakem incelemesinde olduğunu söyler. Bu kitapta hiçbir şey buna dayanmaz.

## Uzun bir ispat

Bir ispatlayıcının bütün sorulara cevaplarını sabitlediğini varsayalım. O zaman ona kimsenin sormasına gerek yoktur: bütün cevaplar uzun bir listeye yazılabilir. Doğrulayıcı paralarını atar, soruları hesaplar ve listenin birkaç yerindeki cevapları okur. Demek ki liste yine yazılı bir ispattır ve okur bunun küçük bir parçasını görür. Bölüm 11, $\mathrm{NP}$ içindeki kümeler için bu parçanın ne kadar küçük olabileceğini sorar.

::: check chk:ipsp-many-provers
1. Neden $\mathrm{IP} \subseteq \mathrm{MIP}$ olur?
2. Bir doğrulayıcı, birbiriyle konuşamayan iki ispatlayıcıya aynı soruyu soruyor. Cevaplar farklıysa ne öğrenir?
3. @thm:ipsp-gni protokolünün birinci turunda bir ispatlayıcının cevapları, gelebilecek her $H$ mesajı için bir satır olmak üzere bir listeye yazılıyor. @ex:ipsp-path-star içindeki yol ve yıldız için kaç satır vardır?
:::
