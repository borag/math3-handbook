---
title: "Açık formül"
source: content/T3-analytic-number-theory/07-explicit-formula/index.md
source_hash: "17e69767"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Asal sayı teoremi $\frac{\psi(x)}{x} \to 1$ olduğunu söyler. @fig:anxf-opening içinde $x \le 100$ için $\psi(x) - x$ farkına bakıyoruz. Bu fark her asal kuvvetinde yukarı sıçrar, bunların arasında ise $-1$ eğimiyle düşer. Gürültüye benzer.

::: figure fig:anxf-opening {fig=t3-anxf-opening width=0.95}
$2 \le x \le 100$ için $\psi(x) - x$ farkı (sıçramaları olan ince siyah çizgi). Turuncu kesikli eğri $\zeta(s)$'nin ilk 10 sıfır çiftinden, mavi düz eğri ise ilk 50 çiftten elde edilmiştir. İki eğri için hiçbir asal kullanılmamıştır.
:::

İki pürüzsüz eğri gürültüyü yakından izler. Bunlar, asallardan söz etmeyen bir listeden gelir: $\zeta(s)$'nin kritik şeritteki sıfırlarının $14.1347$, $21.0220$, $25.0109, \dots$ yükseklikleri. Her sıfır çifti tek bir dalga verir ve eğrilerden biri ilk 10, öteki ilk 50 dalgayı kullanır. Bir fonksiyonun sıfırları asalları nasıl bilebilir?

Riemann cevabı 1859'da bir formül olarak yazdı ve von Mangoldt onu 1895'te ispatladı. Bu bölümde onu, sonlu sayıda sıfır üzerinden bir toplam için bir hata terimiyle birlikte ispatlıyoruz. O zaman asallar üzerine sorular, sıfırların yeri üzerine sorulara dönüşür. Sıfırı olmayan bir bölge, asal sayı teoreminde bir hata terimi verir ve Riemann hipotezi, bu yöntemin verebileceği en iyi hata terimine denktir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- katsayıların bir toplamını, onların Dirichlet serisinin bir integrali olarak, bir hatayla yazmak;
- $\zeta(s)$'nin ve $L(s, \chi)$'nin bir yüksekliğe kadar olan sıfırlarını saymak;
- $\psi(x)$ ve $\psi(x, \chi)$ için açık formülleri ve pürüzsüz bir biçimi ispatlamak;
- sıfırsız bir bölgeyi $\psi(x)$ ve $\pi(x)$ için bir hata terimine dönüştürmek;
- Riemann hipotezinin asallar için ne anlama geldiğini söylemek;
- $\psi(x)$'i sıfırlardan hesaplamak ve sonucun hangi kısmının ispatlanmış olduğunu söylemek.

## Ön koşullar

Bölüm 2, sıfırlar üzerinden çarpımı ve $\frac{\zeta'}{\zeta}$ için formülü (@cor:anzf-log-derivative), fonksiyonel denklemi ve Stirling formülünü (@thm:anzf-stirling) verir. Bölüm 4 aynı olguları $L(s, \chi)$ için verir. Bölüm 6 sıfırsız bölgeyi (@thm:anzr-zeta) verir. N5'ten rezidü teoremini (@thm:res-residue-theorem), argüman ilkesini (@thm:argp-argument-principle) ve Jensen formülünü (@thm:ent-jensen) kullanırız.

Aşikâr olmayan bir sıfır $\rho = \beta_\rho + i\gamma_\rho$ biçiminde yazılır ve $\gamma_\rho$ onun *yüksekliği*dir. İndissiz $\gamma$ Euler sabitidir. $\rho$ üzerinden bir toplam aşikâr olmayan sıfırları dolaşır ve bunların her biri, mertebesi kaç ise o kadar kez tekrarlanır. Bir sıfır *çifti*, $\rho$ ve $\bar\rho$'dur.
