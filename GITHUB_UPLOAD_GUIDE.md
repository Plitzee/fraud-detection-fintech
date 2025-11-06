# 🚀 Hướng Dẫn Upload Lên GitHub

## Bước 1: Tạo Repository Mới Trên GitHub

1. Truy cập https://github.com
2. Click nút **"New"** hoặc **"+"** ở góc trên bên phải
3. Chọn **"New repository"**
4. Điền thông tin:
   - **Repository name**: `fraud-detection-fintech` (hoặc tên bạn muốn)
   - **Description**: "ML-based fraud detection for fintech transactions"
   - Chọn **Public** hoặc **Private**
   - **KHÔNG** check "Initialize with README" (vì đã có sẵn)
5. Click **"Create repository"**

## Bước 2: Upload Bằng Git Commands

Mở PowerShell trong thư mục hiện tại và chạy các lệnh sau:

```powershell
# Di chuyển vào thư mục project
cd "C:\Users\ASUS\Downloads\fraud-detection-fintech-master\fraud-detection-fintech-master"

# Khởi tạo git repository (nếu chưa có)
git init

# Thêm tất cả files vào staging
git add .

# Commit với message
git commit -m "Initial commit: Fraud detection ML project with benchmark"

# Thêm remote repository (thay YOUR_USERNAME bằng username GitHub của bạn)
git remote add origin https://github.com/YOUR_USERNAME/fraud-detection-fintech.git

# Đổi nhánh sang main (nếu cần)
git branch -M main

# Push lên GitHub
git push -u origin main
```

## Bước 3: Nhập Username và Password

Khi push lên GitHub, bạn sẽ được yêu cầu nhập:
- **Username**: GitHub username của bạn
- **Password**: Sử dụng **Personal Access Token** (không phải password thông thường)

### Tạo Personal Access Token:
1. Vào GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click **"Generate new token (classic)"**
3. Chọn scopes: `repo` (full control of private repositories)
4. Generate và copy token (chỉ hiện 1 lần!)
5. Dán token này vào ô password khi git yêu cầu

## 🎯 Cách 2: Upload Qua GitHub Desktop (Dễ Hơn)

1. **Download GitHub Desktop**: https://desktop.github.com/
2. **Install và đăng nhập** vào GitHub account
3. Click **"Add"** → **"Add existing repository"**
4. Browse đến folder: `C:\Users\ASUS\Downloads\fraud-detection-fintech-master\fraud-detection-fintech-master`
5. Click **"Publish repository"** 
6. Chọn **Public** hoặc **Private**
7. Click **"Publish"**

✅ Xong! Repository đã được upload lên GitHub!

## 🎯 Cách 3: Upload Trực Tiếp Qua Web (Nhanh Nhất)

1. Tạo repository mới trên GitHub (như Bước 1)
2. Vào repository vừa tạo
3. Click **"uploading an existing file"**
4. Kéo thả các files vào hoặc click **"choose your files"**
5. Chọn tất cả files trong folder
6. Viết commit message: "Initial commit"
7. Click **"Commit changes"**

⚠️ **Lưu ý**: Cách này không upload được folder .git nên sẽ mất history

## 📝 Files Quan Trọng Đã Được Tạo

✅ `.gitignore` - Loại trừ files không cần thiết
✅ `README.md` - Mô tả project (đã có sẵn)
✅ `requirements.txt` - Dependencies
✅ `fraud_detection_combined.ipynb` - Main notebook

## ⚠️ Lưu Ý Quan Trọng

1. **File CSV lớn**: Nếu `combined_features.csv` > 100MB, GitHub sẽ không cho upload
   - Giải pháp: Dùng Git LFS hoặc uncomment dòng `# *.csv` trong `.gitignore`

2. **Sensitive Data**: Đảm bảo không có API keys, passwords trong code

3. **Notebook Outputs**: Có thể clear outputs trước khi commit để giảm kích thước:
   ```powershell
   # Clear all outputs trong notebook
   jupyter nbconvert --clear-output --inplace fraud_detection_combined.ipynb
   ```

## 🔗 Link Repository

Sau khi upload xong, repository sẽ có link:
```
https://github.com/YOUR_USERNAME/fraud-detection-fintech
```

Share link này để người khác xem project của bạn!
