echo Ejecutando prueba basica
if exist index.html (
  echo TEST OK: index.html existe
  exit /b 0
) else (
  echo TEST FAIL: index.html no existe
  exit /b 1
)
