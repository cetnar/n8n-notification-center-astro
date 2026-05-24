## n8n-notification-center - MVP

### Główny problem
Obsługa błędów i warningów w N8N jest skomplikowana. Kanał musi być zaszyty w Workflow. Dodatkowo, na róznych środowiskach potrzebujemy róznych poziomów logowania i alertowania. . 

### Najmniejszy zestaw funkcjonalności
- Endpoint przyjmujący nowe eventy. 
- Deduplikacja eventów. 
- Przeglądanie eventów w różnych kategoriach. 
- Definiowanie routingu dla poszczególnych kategorii. 
- Przygotowanie integracji z Teams oraz e-mail oraz Datadog. 
- Zapisanie przechodzących eventów. 

### Co NIE wchodzi w zakres MVP
- Skomplikowany workflow do obsługi eventu. 
- Złożona struktura zespołów. 
- SSO i integracja z OAuth. 
- Integracja z innymi kanałami do powiadomień. 
- Aplikacja webowa działająca w Kubernetesie. 

### Kryteria sukcesu
- Uproszczenie workflow'ów w N8N. 
- Redukcja niepotrzebnych alertów oraz łatwiejsze znalezienie konkretnego problemu.

