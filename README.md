# Projeto Agenda Django

Instruções rápidas para configurar o ambiente de desenvolvimento.

## Ativar o ambiente virtual

- PowerShell (recomendado):

```powershell
Set-Location -Path 'H:\PROJETO-AGENDA-DJANGO-23'
.\venv\Scripts\Activate.ps1
```

Se a execução de scripts estiver bloqueada (PowerShell), rode:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```

- CMD:

```cmd
H:
cd \PROJETO-AGENDA-DJANGO-23
venv\Scripts\activate.bat
```

- Git Bash / WSL:

```bash
cd /mnt/h/PROJETO-AGENDA-DJANGO-23
source venv/Scripts/activate
```

## Instalar dependências

```bash
pip install -r requirements.txt
```

## Observações

- O ambiente virtual `venv` já foi criado na raiz do projeto.
- Edite o arquivo `requirements.txt` para adicionar novas dependências.
