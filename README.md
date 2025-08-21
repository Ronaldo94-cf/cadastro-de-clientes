# cadastro-de-clientes ( python )
![cadastro de clientes](https://github.com/user-attachments/assets/54ed817b-630d-4e25-9b28-7bc286869e1b)

Codigo usado em VS CODE :

import streamlit as st

st.title("Cadastro de clientes ")

nome = st.text_input("Digite o nome do cliente")
endereco =st.text_input("Digite o endereco")
dt_nasc = st.date_input("Escolha a data de nascimento")
tipo_cliente = st.selectbox("Tipo de cliente", ["Pessoa fisica", "Pessoa jurídica"])

cadastrar = st.button("Cadastrar cliente")
