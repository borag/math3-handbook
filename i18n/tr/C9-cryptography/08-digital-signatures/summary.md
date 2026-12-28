---
title: Özet
source: content/C9-cryptography/08-digital-signatures/summary.md
source_hash: "7e4f93db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir imza şeması bir $(\mathrm{Gen}, \mathrm{Sign}, \mathrm{Vrfy})$ üçlüsüdür (@def:dsig-scheme). Kendi seçtiği mesajların imzalarını gören hiçbir verimli saldırgan yeni bir mesaj için geçerli bir imza üretemiyorsa şema seçilmiş mesajlar altında taklit edilemezdir (@def:dsig-unforgeable).
- Ders kitabı RSA imzaları taklit edilebilir (@prop:dsig-textbook-rsa). Çakışmaya dirençli bir fonksiyonla özet almak, kısa mesajlar için bir şemayı bütün mesajlara genişletir (@thm:dsig-hash-and-sign).
- Lamport şeması tek bir mesajı tek yönlü değerlerle imzalar (@thm:dsig-lamport). Sağlama toplamlı Winternitz zincirleri değer başına birkaç bit imzalar (@prop:dsig-winternitz) ve tek seferlik anahtarlardan oluşan bir Merkle ağacı $2^h$ mesaj imzalar (@thm:dsig-merkle-many).
- RSA problemi zorsa $H(m)^d \bmod N$ tam tanım kümeli özeti, $q_H + q_S + 1$ kayıpla, rastgele kâhin modelinde taklit edilemezdir (@thm:dsig-fdh). PSS'nin sıkı bir ispatı vardır.
- Schnorr'un protokolünde tek bir taahhüde verilen iki cevap anahtarı verir ve anahtar olmadan bir konuşma kaydı üretilebilir (@def:dsig-identification, @eq:dsig-extract).
- Schnorr imzaları doğrulayıcının yerine taahhüdün ve mesajın bir özetini koyar (@def:dsig-schnorr). Bir özet sorgusunda ayrılan iki çalıştırma anahtarı verir (@lem:dsig-forking), bu yüzden bir taklitçi bir ayrık logaritma verir (@thm:dsig-schnorr).
- DSA ve ECDSA, Schnorr imzalarının akrabasıdır ve yinelenen bir nonce anahtarı verir. Anahtardan ve mesajdan bir sözde rastgele fonksiyonla hesaplanan bir nonce, rastgele bir nonce kadar iyidir (@prop:dsig-deterministic). EdDSA, bir Edwards eğrisi üzerinde bir Schnorr imzasıdır (@alg:dsig-eddsa).
- Bir $H(m)^x$ BLS imzası, bir eşleşmeyle doğrulanan tek bir grup elemanıdır ve hesaplamalı Diffie-Hellman problemi zorsa taklit edilemezdir (@thm:dsig-bls). Birçok imzanın çarpımı bir kerede doğrulanır (@prop:dsig-aggregate); anahtarlar sahiplerine bağlanmadıkça hileli bir anahtar, tek bir mesaj üzerindeki doğrulamayı kırar.
- Sertifika, bir otoritenin bir ad ve bir anahtar için imzasıdır (@def:dsig-certificate). Karşı tarafın adını imzalamayan imzalı bir değişim, bir saldırganın bir tarafın yerini almasına izin verir (@prop:dsig-identity-attack). Yeni üslerle yapılan bir değişimin ileriye dönük gizliliği vardır (@def:dsig-forward-secrecy).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(\mathrm{Gen}, \mathrm{Sign}, \mathrm{Vrfy})$ | anahtar, imzalama ve doğrulama algoritmalarıyla birlikte bir imza şeması | @sec:dsig-opening |
| $pk$, $sk$ | açık anahtar ve gizli anahtar | @sec:dsig-opening |
| $\sigma$ | bir imza | @sec:dsig-opening |
| $\mathsf{Forge}$ | seçilmiş mesajlar altında taklit oyunu | @sec:dsig-opening |
| $w$ | Winternitz zincirlerinin tabanı | @sec:dsig-one-time |
| $q_H$, $q_S$ | bir saldırganın özet sorgularının ve imzalama sorgularının sayıları | @sec:dsig-fdh |
| $g^x$ | Schnorr'un protokolünün $x$ gizli anahtarlı $y = g^x$ açık anahtarı | @sec:dsig-schnorr |
| $(R, s)$ | bir $R = g^k$ taahhüdü ve bir $s = k + ex$ cevabı | @sec:dsig-schnorr |
| $\hat e$ | simetrik bir $\mathbb{G} \times \mathbb{G} \to \mathbb{G}_T$ eşleşmesi | @sec:dsig-bls |
| $\mathit{cert}_A$ | $A$ tarafının sertifikası | @sec:dsig-certificates |
