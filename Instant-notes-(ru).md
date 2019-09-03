# Здесь буду быстрые заметки писать. Главным образом для себя самого чтобы не забыть.

## Распределение компилятором VC стека под переменные, определенные во вложенных областях определения внутри функции

    void foo()
    {
      int a = 0;
      {
        char b[128];
      }
      {
        char b[128];
      }
    }

Необходимый размер (sizeof(a) + sizeof(b) + sizeof(b)) = 260 будет выделен в начале функции. То есть, физически,
данные первой переменной b могут наблюдаться в зоне видимости второй переменной b. Само-собой, если переменные
имеют ctr/dtr то все это работает правильно для каждой из scope'ов. Меня интересовал только момент времени распределения пространства на стеке.

Мне было важно это выяснить для принятия решения о том, использовать ли один общий локальный буфер или разные для каждой зоны видимости.

## Функции для работы с read-write блокировками Windows доступные во всех (или почти во всех) версиях Window

    ntdll.dll

    void WINAPI RtlInitializeResource(LPRTL_RWLOCK rwl);
    void WINAPI RtlDeleteResource(LPRTL_RWLOCK rwl);
    BYTE WINAPI RtlAcquireResourceExclusive(LPRTL_RWLOCK rwl, BYTE fWait);
    BYTE WINAPI RtlAcquireResourceShared(LPRTL_RWLOCK rwl, BYTE fWait);
    void WINAPI RtlReleaseResource(LPRTL_RWLOCK rwl);

    typedef struct _RTL_RWLOCK {
        RTL_CRITICAL_SECTION rtlCS;
        HANDLE hSharedReleaseSemaphore;
        UINT   uSharedWaiters;
        HANDLE hExclusiveReleaseSemaphore;
        UINT   uExclusiveWaiters;
        INT    iNumberActive;
        HANDLE hOwningThreadId;
        DWORD  dwTimeoutBoost;
        PVOID  pDebugInfo;
    } RTL_RWLOCK, *LPRTL_RWLOCK;
