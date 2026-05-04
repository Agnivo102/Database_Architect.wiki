# Latch and Lock:

In real world our door have latch which is a temporary lock where others can open the door without the key and permanent lock where one cannot open the door without the key other than something like breaking in. 

The same concept is applied in our database. 

Note: To update a specific row using where clause need both the update and select permission on the object. That the reason this error is showing when I am trying to update a record even though I have already given the update privilege to this user. 

<img width="685" height="275" alt="image" src="https://github.com/user-attachments/assets/ab8d04d9-73e9-4199-9775-08426178c15b" />

If I used only update statement without the where clause then it wouldn't cause the error. But as I used where clause I also needed the select privilege also. 

<img width="657" height="254" alt="image" src="https://github.com/user-attachments/assets/1d676b07-b4ee-45fd-b91b-ced78ae3c06f" />

See now this works. 

<img width="938" height="414" alt="image" src="https://github.com/user-attachments/assets/6f9750ae-29ce-49ce-b812-6d58c6c8959f" />

<img width="716" height="685" alt="image" src="https://github.com/user-attachments/assets/cf73b0aa-cf47-4d20-89df-1bc22d12fd83" />


