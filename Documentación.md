# Detección de errores

##  Clase Hotel 🏨 
---
+ Se ha detectado un error en la línea 112, más concretamente un error de compilación:
<img width="1015" height="379" alt="image" src="https://github.com/user-attachments/assets/cb3f4e16-35dc-4e48-ac20-52064fb721c7" />

Da un error porque nunca llegamos a ese return, por lo tanto sobra, por lo que precederemos a su eliminación:

<img width="640" height="156" alt="image" src="https://github.com/user-attachments/assets/bc418cc6-013c-4203-8868-abbc703e57b9" />

+ En el mismo método se ha detectado un uso excesivo de ifs, por lo que procederemos a eliminar el early return:
<img width="1198" height="579" alt="image" src="https://github.com/user-attachments/assets/57d4a60c-a2fb-473c-b214-b7828fa8b013" />

                                                                 ⬇️ 

<img width="1215" height="1087" alt="image" src="https://github.com/user-attachments/assets/21f0a555-7cdb-41c1-a157-57dd22debcec" />

> [!NOTE]
> Como podemos apreciar el código ha cambiado al hacer esto

+ Se ha detectado un fragmento de código el cual lo separaremos puesto que este código es excesivo:
<img width="696" height="95" alt="image" src="https://github.com/user-attachments/assets/e4856de2-70a9-430b-99e7-c95a79e3114d" />

                                                                 ⬇️ 

<img width="731" height="151" alt="image" src="https://github.com/user-attachments/assets/e197d3f7-6a12-46e4-9629-d8c9e1db84a4" />
<img width="300" height="36" alt="image" src="https://github.com/user-attachments/assets/20be4e9e-49ab-4769-aa3b-b2c8a854c9be" />

+ Se procede también a crear un método para generar una reserva:
<img width="990" height="233" alt="image" src="https://github.com/user-attachments/assets/12ec8428-cb78-47dd-bf42-ee94d9908148" />

                                                                    ⬇️

<img width="1028" height="122" alt="image" src="https://github.com/user-attachments/assets/5a1f9852-47b4-4a60-8449-9b93ab4ac44a" />

+ Se procede a extraer y crear un nuevo metodo para suprimir el exceso de for:
<img width="892" height="187" alt="image" src="https://github.com/user-attachments/assets/d6af3e04-83e3-47f5-be94-f02d7120d044" />

                                                                    ⬇️

<img width="908" height="274" alt="image" src="https://github.com/user-attachments/assets/938fc07b-e84f-4d19-83ad-32b0c20b8fb1" />

+ Se ha detectado que se puede crear otro método fuera visualizando como queda el for:
<img width="725" height="330" alt="image" src="https://github.com/user-attachments/assets/3a55ff54-7a1a-425c-b91f-e1133df038b7" />

                                                                     ⬇️

<img width="988" height="426" alt="image" src="https://github.com/user-attachments/assets/6b3defb5-810f-4f16-8d92-a4ed2be32b99" />

+ Se ha detectado un exceso de comentarios por lo que se procederá a su eliminación:
<img width="911" height="136" alt="image" src="https://github.com/user-attachments/assets/acd3d78c-c374-47ca-8645-a8aa4fb7f890" />

                                                                     ⬇️

<img width="321" height="33" alt="image" src="https://github.com/user-attachments/assets/10454275-4806-40d0-be06-da02bf2b1aa2" />

+ Método duplicado y complejo, por lo que se procederá a su eliminación:
<img width="978" height="173" alt="image" src="https://github.com/user-attachments/assets/d959a5e7-bbb0-463f-ab6f-7d4b51adab82" />

---
## Clase Habitación 🏠 

+ Se ha detectado un método que no se llama ni se necesita en el resto de las clases, por lo que se procederá a su eliminación:
<img width="633" height="236" alt="image" src="https://github.com/user-attachments/assets/d40e8973-b121-4355-9850-1f6f14832a35" />


---
---
## Clase Reserva 🧾 
+ Se ha detectado el uso de magical numbers por loq ue se procederá a convertitrlos en constantes:
<img width="755" height="240" alt="image" src="https://github.com/user-attachments/assets/e8889af7-9690-4bdc-a837-b017da7eaed6" />

                                                                 ⬇️ 

<img width="719" height="214" alt="image" src="https://github.com/user-attachments/assets/b0f9996e-271a-4d8d-9806-e1e29a65391b" />

+ Se ha detectado el uso de nombres incorrectos en las variables por lo que se reemplazarán por nombres adecuados:
<img width="744" height="173" alt="image" src="https://github.com/user-attachments/assets/937252ff-9bbb-4819-8e70-9cc9dc24eae2" />

                                                             ⬇️ 

<img width="829" height="481" alt="image" src="https://github.com/user-attachments/assets/bdeaa174-d45f-4745-94af-6de1ba3bedaa" />

+ Se ha detectado que el método mostrarReserva no es llamado en ningún momento por lo que procederemos a su eliminación:
<img width="1237" height="187" alt="image" src="https://github.com/user-attachments/assets/625b4f48-afe4-4f4c-a0c6-95242bfbb665" />

---

---
## Clase Cliente 🚹 
+ No se ha detectado nada que refactorizar
---

---
## Clase Main ✅ 
+ Se ha detectado que el menú es confuso y con un orden inadecuado:
<img width="633" height="240" alt="image" src="https://github.com/user-attachments/assets/b46c0bae-42ff-474a-829d-21018e204c9d" />

                                                               ⬇️

<img width="616" height="234" alt="image" src="https://github.com/user-attachments/assets/23933806-4366-4982-9f53-b4b138a1fa6a" />

<img width="560" height="254" alt="image" src="https://github.com/user-attachments/assets/13396726-662f-4da9-9091-20df12663d30" />

+ Se ha creado un método para precargar datos fuera del método principal:
<img width="837" height="308" alt="image" src="https://github.com/user-attachments/assets/1da31600-5185-4f96-9284-d7f7178d7921" />

                                                               ⬇️
<img width="969" height="369" alt="image" src="https://github.com/user-attachments/assets/08dfefbd-9d28-4feb-94a3-1105799a4a15" />


+ El case Registrar_Cliente lo convertiremos en un método:
<img width="598" height="857" alt="image" src="https://github.com/user-attachments/assets/8a465b94-aaf8-47d8-a394-f6407b05dc23" />
 
                                                               ⬇️

<img width="611" height="864" alt="image" src="https://github.com/user-attachments/assets/6af3ebda-5ac5-4bb5-a884-140862187209" />

+ Este método sigue siendo grande por lo que lo simplificaremos de la siguiente manera, cada while lo convertiremos en un método:

                                                               ⬇️

<img width="526" height="223" alt="image" src="https://github.com/user-attachments/assets/e3a4843a-c5fc-43f6-b591-e7a9e2b3ad7e" />


+ Al igual que con el case anterior se creará un método para el case Registrar_Habitacion:

<img width="778" height="255" alt="image" src="https://github.com/user-attachments/assets/e9d9d471-0761-4248-bc64-d9e0181c0720" />


+ Crearemos otro para Reservar_habitacion:

<img width="727" height="804" alt="image" src="https://github.com/user-attachments/assets/ae1210cc-d218-47d5-be01-2eaf29a45e05" />

Dando como resultado un  main más limpio:

<img width="997" height="968" alt="image" src="https://github.com/user-attachments/assets/538c0d94-ee64-4fef-93ae-9f78c4c93315" />

---






