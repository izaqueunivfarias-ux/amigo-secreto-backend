# amigo-secreto-backend
# Ativar o ambiente virtual e adicionar o gunicorn
cd /home/ubuntu/amigo-secreto-backend
source venv/bin/activate
pip install gunicorn
pip freeze > requirements.txt
