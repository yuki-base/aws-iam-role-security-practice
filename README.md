# 🔐 AWS IAM Role Security Practice

## 📌 Overview

This project demonstrates secure AWS IAM design using the principle of least privilege.  
（最小権限の原則に基づいたAWS IAM設計を実践したプロジェクトです。）

I implemented:
- IAM users with restricted permissions  
  （権限を制限したIAMユーザーの作成）
- Custom IAM policy using JSON  
  （JSONでカスタムポリシーを作成）
- IAM role attached to EC2  
  （EC2にIAMロールをアタッチ）
- Secure S3 access without storing access keys  
  （アクセスキーを保存せずにS3へ安全にアクセス）

---

## 🔑 Key Security Concepts

### 1. Least Privilege
Permissions were limited to only necessary S3 actions.  
（必要最小限のS3操作のみに権限を制限しました。）

### 2. IAM Role vs IAM User
IAM roles provide temporary credentials instead of long-term access keys.  
This reduces the risk of credential leakage.  
（IAMロールは長期的なアクセスキーではなく一時的な認証情報を発行するため、情報漏えいリスクを下げることができます。）

---

## 🏗 Architecture

EC2 → IAM Role → S3  
(No long-term credentials stored on the instance)  
（EC2にアクセスキーを保存せず、安全にS3へアクセスする構成）

---

## 🎯 What I Learned

- How to design minimal permission policies  
  （最小権限ポリシーの設計方法）
- Why temporary credentials improve security  
  （一時的認証情報がなぜ安全なのか）
- How AWS manages role-based authentication  
  （AWSのロールベース認証の仕組み）
