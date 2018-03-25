# Общие правила

## Примеры кода

### Декларация класса
    //
    // Descr: Комментарий к классу (первая строка)
    //   продолжение комментария к классу на следующей строки с отступом в 2 пробела.
    //
    class Cls : public BaseCls {
    public:
    	Cls();
    	int    MemberFunc01(long * pID, const void * pData, size_t dataLen);
    	int    MemberFunc02(long id);
    	const void * MemberFunc03(long id, size_t * pDataLen) const;
    private:
    	virtual void VirtualMemberFunc04(void * pItem);
    
    	long   LastId;
    };

Этот пример демонстрирует следующие особенности: 
* Наименования классов и структур начинается с прописной буквы
* Наименования членов классов и структур так же начинаются с прописных букв
* Открывающая скобка { для декларации находится на той же строке, что и наименование декларации
* Ключевые слова public, private, protected для членов класса стартуют с той же позиции строки,
что и ключевое слово class (struct, union, enum)

### Определение функции (не ищите в ней смысл - это просто пример оформления текста)
    int Foo(int paramA, double paramB, const void * pParamC, char * pParamD)
    {
        int   ok = 1;
        int   local_var1 = 0;
        double local_var2 = 0.0; // простые типы крайне рекомендуется инициализировать при объявлении
        SomeObject * p_temp_obj = 0; // Указатель ОБЯЗАТЕЛЬНО инициализируется
        if(paramA > 0) {
            p_temp_obj = new SomeObject(pParamC);
            if(!p_temp_obj)
                ok = 0;
        }
        if(ok) {
            if(pParamD) {
                for(uint i = 0; i < 100; i++) {
                    local_var2 += 0.002;
                    pParamD[i] = (char)(local_var2 * 1.9);
                }
            }
            while(local_var2 > 0.0) {
                local_var2 -= 0.001;
            }
        }
        if(p_temp_obj && local_var1) do {
            p_temp_obj->Method(--local_var1);
        } while(local_var1 > 0);
        delete p_temp_obj; // Перед вызовами delete и free указатель никогда не проверяется на !0
        return ok;
    }


## Отступы
Для отступов в тексте кодов применяется символ табуляции. Кроме как в начале строки символы табуляции не 
должны нигде более использоваться (разделение между токенами внутри строки - только пробелы). 

