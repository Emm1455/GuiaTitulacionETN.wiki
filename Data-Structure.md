Welcome to the GuiaTitulacionETN wiki!
Here is the json structure of our data:
### Backend:
``` json
{
  "requirements": "Haber aprobado 40 materias de carrera ~ 8vo semestre",
  "name": "profile",
  "notes": [
    "A partir del momento de registro del perfil se tienen 4 semestres para terminar el proyecto de grado, posterior a eso se debe elegir otro tema y reiniciar el trámite."
  ]
}

{
  "type":"Academic",
  "text":"Inscripción en la materia",
  "content": [
    "Ingresar al sistema académico",
    "Elegir la opción de inscripción",
    "Ingresar nombre de tutor y ..."
  ],
  "place":"http://sisacademico.umsa.edu.bo/mi/",
  "stage":"profile",
  "duration":5,
  "number":"1"
}

{
  "type":"Paperwork",
  "text": "Preparar perfil de proyecto de grado con guía del tutor",
  "content":[

  ],
  "place":"",
  "stage":"profile",
  "duration":5,
  "number":"2"
}
```
### FrontEnd:
```json
{
  "title":"Preparación de perfil",
  "requirements": "Haber aprobado 40 materias de carrera ~ 8vo semestre",
  "name": "profile",
  "notes": [
    "A partir del momento de registro del perfil se tienen 4 semestres para terminar el proyecto de grado, posterior a eso se debe elegir otro tema y reiniciar el trámite."
  ],
  "data": [
    {
      "type":"Academic",
      "content": [
        "Ingresar al sistema académico",
        "Elegir la opción de inscripción",
        "Ingresar nombre de tutor y ..."
      ],
      "place":"http://sisacademico.umsa.edu.bo/mi/",
      "duration":"2 a 5 días",
      "number":"1"
    },
    {
      "type":"Paperwork",
      "content":[],
      "place":"Kardex",
      "duration":"2 a 5 días",
      "number":"2"
    }
  ]
}
```
### Respuesta a login
```json
{
	"message": "Loggeado correctamente",
	"body": {
		"name": "erick campos emerson",
		"rol": "user",
		"token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1aWQiOiI2NDYxNjg1ZDk1NjY4ZjA3NGYwNzZjNzciLCJpYXQiOjE2ODQxMTY1OTIsImV4cCI6MTY4NDEzMDk5Mn0.Mgb5aFIrkousITqxThVcMXV0MxFiod9b8mTqKZEwbDU",
		"trajectory": [
			{
				"_id": "6461685d95668f074f076c7a",
				"studentId": "6461685d95668f074f076c77",
				"stage": "profile",
				"steps": [],
				"__v": 0
			},
			{
				"_id": "6461685d95668f074f076c7b",
				"studentId": "6461685d95668f074f076c77",
				"stage": "proyecto_de_grado",
				"steps": [
					20
				],
				"__v": 10
			}
		]
	}
}
```


