1. Tải file cần thiết trong file requirements.txt:
pip install -r /path/to/requirements.txt

2. Tạo tài khoản ClarifAI và Google Studio
- ở file final.py:
thay PAT = 'Key ClarifAI' cho PAT = os.getenv('CLARIFAI_PAT')
thay GOOGLE_AI_STUDIO = ('GOOGLE_API_KEY mới tạo') thay cho GOOGLE_AI_STUDIO = os.environ.get('GOOGLE_API_KEY')
- ở file tools/gemini_tools.py:
thay GOOGLE_AI_STUDIO = ('GOOGLE_API_KEY mới tạo') thay cho GOOGLE_AI_STUDIO = os.environ.get('GOOGLE_API_KEY')

3. chạy vỡi cú pháp trong cmd: 
streamlit run đường_dẫn/final.py

3.1. nếu streamlit báo lỗi không tồn tại thì làm theo hướng dẫn cài treamlit trong anaconda: https://www.geeksforgeeks.org/streamlit-introduction-and-setup/
 