# Todo API - Exercicio 4.1 
 
API REST em FastAPI para gerenciamento de tarefas em memoria (POST, GET e PUT). 
 
## Como rodar 
 
```bash 
pip install -r requirements.txt 
uvicorn app.main:app --port 8000 
```
 
## Rotas 
- `GET /health` 
- `POST /tarefas` 
- `GET /tarefas/{id}` 
- `GET /tarefas` 
- `PUT /tarefas/{id}`
