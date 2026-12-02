# Bramka CWV

Lokalne sprawdzenie pozycji rozliczeniowej NFZ, zanim powstanie komunikat SWIAD. Silnik w Pythonie łapie błędy, które oddział i tak odrzuci: brak ICD-10, skierowanie w AOS, budowę NPWZ i PESEL, teryt, godzinę przyjęcia nagłego oraz — gdy podasz wynik — eWUŚ, potencjał personelu i rejestrację w CeR.

To nie jest walidator oddziału wojewódzkiego i nie wysyła nic do Funduszu. Pełny wykaz Centralnych Warunków Walidacji i Centralnych Reguł Weryfikacji ma kilkaset reguł. Tu jest podzbiór, który da się ocenić z samej pozycji.

## Uruchomienie

```bash
python3 -m cwv < pozycja.json
python3 -m unittest cwv.tests.test_validate
