# Evidências — Partes 1 e 2

## Identificação
Nome do aluno: Ana Beatriz
Turma: 3A
Data: 14/05/2026

---

## 1. Link do meu repositório GitHub
https://github.com/04aanabeatriz/backend-em-insert

---

## 2. git remote -v

origin  https://github.com/04aanabeatriz/backend-em-insert.git (fetch)
origin  https://github.com/04aanabeatriz/backend-em-insert.git (push)

---

## 3. git log --oneline

5064c3c Atualiza rota raiz com pesquisa por data  
4ffe899 Rename project section from 'Parte 2' to 'Insert'  
ea330b7 Inserção de 3 registros de leituras  
dba6585 Filtra Leituras por data  
ba38040 Update DB_PASSWORD in .env-exemplo  
3a9d2b0 Commit inicial  

---

## 4. git status

On branch main  
Your branch is up to date with 'origin/main'.  

Untracked files:  
EVIDENCIAS_PARTES_1_E_2.md  

---

## 5. npm run dev

Servidor rodando em http://localhost:3000  
Banco db_em já existe.  
Conexão com PostgreSQL realizada com sucesso.  
Tabela sincronizada com sucesso.  
Tabela leituras já possui dados.  

---

## 6. /api/leituras

(cole aqui o JSON que aparece no navegador)

---

## 7. /

GET /api/leituras  
GET /api/leituras/data/2026-04-01  

---

## 8. /api/leituras/data/2026-04-01

(cole aqui o resultado da consulta da data)

---

## 9. data inválida

Erro de formato de data ou retorno vazio (cole exatamente o que apareceu)

---

## 10. rota raiz (código)

app.get('/', (req, res) => {
  res.send('API de Leituras funcionando');
});

---

## 11. conclusão

Consegui concluir todas as partes do projeto e enviar para o GitHub.