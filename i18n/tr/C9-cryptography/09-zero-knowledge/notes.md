---
title: Notlar
source: content/C9-cryptography/09-zero-knowledge/notes.md
source_hash: "76a547f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Goldwasser, Micali ve Rackoff etkileşimli ispatları, bir ispatın verdiği bilgiyi ve simülatörü tanımladılar; ilk sürüm 1985'tedir [@goldwassermicalirackoff1989]. Örnekleri, bir sayının $N$ modülünde bir kare olduğunun ispatıydı; bu @exr:zkpf-squares alıştırmasıdır. Goldreich, Micali ve Wigderson, çizge izomorfizması ve izomorf olmayan iki çizge için ispatları ve taahhütlerden 3 renkle boyama için ispatı, dolayısıyla verimli kontrolü olan her önerme için ispatı verdiler [@gmw1991]. Naor herhangi bir sözde rastgele üreteçten bir taahhüt kurdu [@naor1991], Pedersen de $g^m h^r$ kutusunu sırların paylaşılması için yaptı [@pedersen1992].

Fiat ve Shamir, önce $N$ modülündeki kareköklerle bir ispat için, doğrulayıcının meydan okumasının yerine bir özet koydular [@fiatshamir1987]. Schnorr, asal mertebeli bir gruptaki protokolü ve ondan gelen imzayı verdi [@schnorr1991]. Chaum ve Pedersen eşit logaritmaları ispatladılar [@chaumpedersen1993]; Cramer, Damgård ve Schoenmakers birkaç önermeden birini ispatlamak için meydan okumayı böldüler [@cramer1994]. Bernhard, Pereira ve Warinschi 2012'de, önermeyi içermeyen bir özetin gerçek bir oylama sisteminin ispatlarını bozduğunu gösterdiler [@bernhard2012].

@lem:zkpf-schwartz-zippel Schwartz [@schwartz1980] ve Zippel [@zippel1979] tarafından bulundu. Bootle, Cerulli, Chaidos, Groth ve Petit logaritmik büyüklükteki ilk katlama argümanını verdiler [@bootle2016], Bünz ve ortak yazarları da onu Bulletproofs ile $2 \log_2 n$ grup elemanına indirdiler [@bunz2018]. Kısım 9.8'deki polinom taahhüdünü Kate, Zaverucha ve Goldberg yaptı [@kate2010].

## Buradan nereye

Kısım 9.1 ve 9.2'nin ispatları hiçbir varsayım gerektirmez, Kısım 9.4'ün Naor'un kutularıyla yapılan ispatı ise yalnızca bir sözde rastgele üreteç gerektirir. Sonraki kısımlar, ayrık logaritmaların zor olduğu gruplarda çalışır. Bölüm 6'nın belirttiği gibi, bir kuantum bilgisayar ayrık logaritmaları polinom zamanda bulur. Bölüm 11, böyle bir saldırının bilinmediği şemalara döner. Fiat-Shamir dönüşümü bir gruba ihtiyaç duymaz: her Sigma protokolüne uygulanır ve @thm:zkpf-fiat-shamir yalnızca @def:zkpf-sigma içindeki üç özelliği ve tahmin edilmesi zor bir ilk mesajı kullanır. Hesaplamaların kısa ispatları, Kısım 9.8'deki gibi, @lem:zkpf-schwartz-zippel ile polinomlar için bir taahhüdü birleştirir.

## Başka kitaplar

[@goldreich2001, Bölüm 4], Kısım 9.1-9.4'ün sonuçlarını tam bir özenle ispatlar ve bilgi ispatları ile paralel turları ele alır. [@bonehshoup2023, Bölüm 19 ve 20], Sigma protokollerini, Fiat-Shamir dönüşümünü ve gruplardaki bağıntıların ispatlarını kesin sınırlarla ele alır. [@arora2009, Bölüm 8], etkileşimli ispatları karmaşıklık teorisi içindeki yerine koyar.
