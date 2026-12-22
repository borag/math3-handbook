---
title: "Notlar"
source: content/P4-stochastic-processes/03-harmonic-drift/notes.md
source_hash: "fe58063a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

George Pólya 1921'de, bir kafes üzerindeki rastgele yürüyüşün başlangıcına dönüp dönmediğini sordu ve iki boyut ile üç boyut arasındaki değişikliği buldu [@polya1921]. Joseph Doob'un 1953 tarihli kitabı, martingaller ve üst martingaller için yakınsaklık teoremlerini standart bir araç yaptı [@doob1953]. Bu bölümün ölçütü adını, F. G. Foster'ın aynı yıl yayımlanan, kuyruk süreçlerinin matrisleri üzerine makalesinden alır [@foster1953]. Ölçütün ikinci adı, diferansiyel denklemler için fonksiyonları bağlantı kısmının konusu olan Aleksandr Lyapunov'a gönderme yapar. Sean Meyn ve Richard Tweedie sürüklenme koşullarını genel durum uzayları üzerindeki zincirlere genişletti ve kitapları standart kaynaktır [@meyn2009].

## Buradan nereye

Karışma zamanları üzerine olan sıradaki bölüm, bir zincirin durağan dağılımına ne kadar hızlı yaklaştığını sorar ve sürüklenme koşulları, bir bağlaşımın başlayabilmesinden önceki zamanı denetler. Sürekli zamanlı zincirler bölümü sürüklenme koşullarına yeni bir soru için ihtiyaç duyar: bir zincir sonlu bir zamanda sonsuz sayıda sıçrama yapabilir mi? Brown hareketi üzerine sonraki bölümler $Pf - f$'nin yerine $f$'nin Laplasyeninin yarısını koyar ve orada kalıcılık ile geçiciliğe $\log |x|$ ve $|x|^{2 - d}$ fonksiyonları karar verir.

## Başka kitaplar

James Norris (1997) ulaşma olasılıklarını negatif olmayan minimal çözümler olarak, kalıcılığı ve geçiciliği de aynı araçlarla ele alır [@norris1997]. Rick Durrett (2019) martingal yakınsaklık teoremlerini ve zincirleri aynı kitapta verir [@durrett2019]. Sean Meyn ve Richard Tweedie (2009) kararlılık için sürüklenme koşullarını, genel durum uzayları için, bütünüyle geliştirir [@meyn2009].

## Lean

Mathlib'de `MeasureTheory.Supermartingale` ve alt martingaller için yakınsaklık teoremi olan `MeasureTheory.Submartingale.exists_ae_tendsto_of_bdd` vardır. @exr:drift-lean-supermartingale, @lem:drift-supermartingale lemmasının hâlini ondan türetir. Rastgele bir anda durdurulan süreç `MeasureTheory.stoppedProcess` adını taşır. Mathlib'de bir geçiş matrisinin harmonik fonksiyonları, sürüklenme ile bir kalıcılık ölçütü ve Foster-Lyapunov ölçütü yoktur [@mathlib2026].
