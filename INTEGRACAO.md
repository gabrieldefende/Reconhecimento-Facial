# Guia rápido de integração no Flowly 2.0

Use este checklist ao mesclar os arquivos deste repositório no clone do [flowly-2.0](https://github.com/FATEC-Mobile-Group/flowly-2.0).

## Arquivos novos (copiar inteiros)

### API (`flowly_api/`)

- `models/FaceProfile.js`
- `routes/faceRoutes.js`
- `controllers/faceController.js`
- `services/faceService.js`
- `utils/faceAuth.js`

### Python

- Pasta completa `flowly_iot_face/` (`main.py`, `requirements.txt`, `.env.example`)

### Web

- `src/components/face/` (3 componentes)
- `src/styles/components/FaceCapture.css`
- `src/styles/components/FaceAuthStep.css`

### Mobile

- `lib/src/services/face_service.dart`
- `lib/src/screens/auth/face_auth_screen.dart`
- `lib/src/screens/profile/face_profile_screen.dart`

## Arquivos alterados (substituir ou mesclar com cuidado)

| Arquivo | O que mudou |
|---------|-------------|
| `flowly_api/models/User.js` | Campos `faceEnrollmentOffered`, `faceEnrollmentSkipped` |
| `flowly_api/controllers/authController.js` | Login condicional (face verify / convite) |
| `flowly_api/controllers/userController.js` | Campos extras no `/users/me` |
| `flowly_api/config/config.js` | Bloco `face.*` |
| `flowly_api/app.js` | Rota `/api/face` |
| `flowly_api/.env.example` | Variáveis `FACE_*` |
| `flowly_frontend/src/pages/auth/AuthPage.jsx` | Fluxo pós-login facial |
| `flowly_frontend/src/pages/user/PerfilUser.jsx` | Seção cadastro facial |
| `flowly_frontend/src/config/config.js` | Endpoints face |
| `flowly_frontend/src/config/routes.js` | Rota `/perfil` para user |
| `flowly_mobal/lib/src/services/auth_service.dart` | Respostas faciais + `persistAuthSession` |
| `flowly_mobal/lib/src/models/auth_result.dart` | Flags de face |
| `flowly_mobal/lib/src/screens/auth/login_screen.dart` | Navegação face |
| `flowly_mobal/lib/src/screens/profile/profile_screen.dart` | Menu verificação facial |
| `flowly_mobal/lib/src/app/flowly_router.dart` | Rota `/perfil/verificacao-facial` |

## Variáveis obrigatórias (`flowly_api/.env`)

```env
FACE_SERVICE_URL=http://localhost:5001
FACE_MATCH_THRESHOLD=0.4
FACE_SESSION_EXPIRES_IN=5m
FACE_ENROLL_SESSION_EXPIRES_IN=10m
```

## Teste após integrar

1. `GET http://localhost:5000/api/face/health` → `"api": "ok"`
2. Login como **user** verificado → convite ou verificação facial
3. Login como **admin** → sem face (inalterado)

Veja **[SETUP_FACE.md](./SETUP_FACE.md)** para instalação completa.
