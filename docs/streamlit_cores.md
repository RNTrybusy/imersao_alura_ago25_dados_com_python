## Cores do Streamlit
O widget `st.multiselect` do Streamlit não oferece um parâmetro direto para atribuir cores diferentes a opções individuais dentro do suspensão ou nas tags selecionadas. No entanto, você pode alcançar esse efeito injetando CSS personalizados usando o `st.markdown` com `unsafe_allow_html = True.`

### Parâmetro usado `unsafe_allow_html = True` e html:
```python
st.html("""
<style>
/* Muda a cor dos seletores de filtro para todos os itens do multiselect */
span[data-baseweb="tag"] {
    background-color: #440154;
}
</style>
""", unsafe_allow_html=True)
```