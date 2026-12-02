# Vale a pena no Recheio?

App familiar para comparar preços entre o Recheio e o Continente.

- `index.html` — a app (HTML/JS num só ficheiro)
- Base de dados: Supabase, projeto **Precos-Familia** (tabelas `produtos`, `registos`, `familia`)
- Acesso: só os emails presentes na tabela `familia` conseguem ler e gravar (Row Level Security)
- Leitura de etiquetas: Tesseract.js, no próprio telemóvel (gratuito)

Para dar acesso a mais alguém, no SQL Editor do Supabase:

```sql
insert into public.familia (email, nome) values ('email@exemplo.pt', 'Nome');
```
