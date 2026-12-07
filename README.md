# Monitoramento de APIs — Python + Flask

Aplicação web desenvolvida com **Python e Flask** para monitorar APIs, verificar seus status de resposta HTTP e visualizar os resultados em uma interface web.

O projeto foi desenvolvido com o objetivo de praticar desenvolvimento Backend, consumo de APIs HTTP, tratamento de respostas e integração entre Python e interface web.

## Tecnologias utilizadas

- **Python** — linguagem principal da aplicação.
- **Flask** — desenvolvimento da aplicação web e gerenciamento de rotas.
- **Requests** — realização de requisições HTTP.
- **HTML5** — estrutura das páginas.
- **CSS3** — estilização da interface.
- **Git e GitHub** — versionamento e gerenciamento do código.

## Funcionalidades

- Monitoramento de APIs por meio de requisições HTTP.
- Verificação dos códigos de status HTTP.
- Identificação de APIs online, indisponíveis e respostas com erros.
- Medição do tempo de resposta em milissegundos.
  
- Classificação da velocidade de resposta:
  
  - RÁPIDA: abaixo de 300 ms.
  - NORMAL: entre 300 ms e 1.000 ms.
  - LENTA: acima de 1.000 ms.
    
- Timeout de 10 segundos para as requisições.
- Tratamento de exceções durante o monitoramento.
- Exibição dos resultados do monitoramento.

## Como executar o projeto

### Pré-requisitos

- Python 3 instalado.
- Git instalado.

### 1. Clone o repositório

```bash
git clone https://github.com/EduardoCosta71/Monitoramento-de-APIs-Python-Flask.git
```

### 2. Acesse a pasta

```bash
cd Monitoramento-de-APIs-Python-Flask
```

### 3. Crie um ambiente virtual

```bash
python -m venv venv
```

### 4. Ative o ambiente virtual

No Windows:

```bash
venv\Scripts\activate
```

### 5. Instale as dependências

```bash
pip install -r requirements.txt
```

### 6. Execute a aplicação

```bash
python app.py
```

Acesse no navegador:

```text
http://127.0.0.1:5000
```

## Conhecimentos praticados

- Desenvolvimento Backend com Python e Flask.
- Organização de rotas em aplicações web.
- Consumo de APIs utilizando requisições HTTP.
- Tratamento de respostas e códigos de status HTTP.
- Integração entre Backend e Frontend.
- Organização e versionamento de código com Git e GitHub.

## Melhorias futuras

- [ ] Armazenar APIs cadastradas em banco de dados.
- [ ] Registrar histórico de verificações.
- [ ] Implementar monitoramento periódico.
- [ ] Criar testes automatizados.
- [ ] Aprimorar a apresentação dos resultados.

## Autor

**Eduardo Costa Borges**

Estudante de Análise e Desenvolvimento de Sistemas, com foco em Desenvolvimento Backend.

- **GitHub:** [EduardoCosta71](https://github.com/EduardoCosta71)
- **LinkedIn:** [Eduardo Costa Borges](https://www.linkedin.com/in/eduardocostaborges/)

---

Projeto desenvolvido para fins de aprendizado e prática de desenvolvimento Backend com Python e Flask.
