# <h1 align="center">Laporan Praktikum Modul 14 - GRAPH</h1>
<p align="center">muh rifqi irwanto - 109082500016</p>

## Dasar Teori
Graph merupakan struktur data non-linear yang menggambarkan keterkaitan sekumpulan objek. Objek tersebut direpresentasikan sebagai vertex, sedangkan hubungan yang menghubungkan dua vertex disebut edge. Tidak seperti struktur data linear yang menyimpan elemen secara berurutan, graph memungkinkan sebuah simpul mempunyai hubungan dengan beberapa simpul lain. Karena itu, graph dapat digunakan untuk menggambarkan jaringan pertemanan, koneksi perangkat, maupun jalur perjalanan.

Berdasarkan arah hubungannya, graph dibedakan menjadi directed graph dan undirected graph. Pada directed graph, edge memiliki arah sehingga hubungan dari vertex pertama ke vertex kedua tidak otomatis menunjukkan hubungan sebaliknya. Sebaliknya, undirected graph tidak menetapkan arah pada edge, sehingga koneksi antara dua vertex berlaku untuk keduanya. Graph juga dapat memiliki bobot pada edge. Jenis ini disebut weighted graph dan bobotnya dapat menyatakan jarak, waktu, atau biaya.

### A. Unsur dan Karakteristik Graph
Beberapa istilah yang perlu dipahami ketika mempelajari graph adalah:
1. **Vertex** adalah simpul yang mewakili objek atau data di dalam graph.
2. **Edge** merupakan sisi yang menghubungkan satu vertex dengan vertex lainnya.
3. **Path** adalah urutan simpul yang dilewati melalui edge untuk mencapai suatu tujuan.
4. **Cycle** merupakan lintasan yang berawal dan berakhir pada simpul yang sama.
5. **Degree** menyatakan banyaknya edge yang bersinggungan dengan suatu vertex.
6. **Connected Component** adalah bagian graph yang simpul-simpulnya saling dapat dijangkau.

Graph tidak harus mempunyai satu simpul utama seperti root pada tree. Selain itu, graph dapat memiliki siklus dan dapat terdiri atas beberapa kelompok simpul yang tidak saling terhubung. Sifat-sifat tersebut membuat graph sesuai untuk memodelkan relasi yang lebih beragam.

### B. Penyimpanan Graph dan Algoritma Traversal
Salah satu cara menyimpan graph adalah menggunakan adjacency list. Pada implementasi praktikum ini, konsep tersebut dibangun dengan struktur multi linked list. Setiap node utama mewakili vertex dan memiliki pointer menuju daftar edge yang menyimpan alamat simpul tetangganya. Dengan penyimpanan seperti ini, hubungan dapat ditambahkan secara dinamis.

Penelusuran atau traversal dilakukan untuk mengunjungi simpul-simpul dalam graph. Dua metode yang digunakan pada praktikum adalah sebagai berikut.

#### 1. Breadth First Search (BFS)
BFS mengunjungi simpul berdasarkan jaraknya dari simpul awal. Simpul awal diproses terlebih dahulu, kemudian tetangga-tetangganya dimasukkan ke antrean untuk dikunjungi. Struktur queue menerapkan prinsip FIFO (*First In, First Out*), sehingga simpul yang lebih dahulu masuk akan diproses lebih dahulu.

#### 2. Depth First Search (DFS)
DFS menelusuri salah satu jalur sedalam mungkin sebelum kembali ke simpul sebelumnya untuk mencoba jalur lain. Proses kembali ke jalur sebelumnya disebut *backtracking*. DFS dapat dibuat dengan rekursi atau stack. Pada implementasi rekursif, pemanggilan fungsi akan berlanjut ke tetangga yang belum dikunjungi.

#### 3. Penanda Kunjungan (*Visited*)
Ketika traversal dilakukan, setiap vertex perlu diberi penanda apakah sudah dikunjungi atau belum. Atribut `visited` mencegah simpul yang sama diproses berulang kali, khususnya ketika graph memiliki siklus. Sebelum traversal baru dimulai, status tersebut dapat dikembalikan ke kondisi awal melalui prosedur reset.

## Guided 

### 1. graph.h

```C++
#ifndef GRAPH_H
#define GRAPH_H
#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode
{
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge
{
    adrNode Node;
    adrEdge Next;
};

struct Graph
{
    adrNode First;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph data);
adrEdge AlokasiEdge(adrNode nodeTujuan);
void InsertNode(Graph &G, infoGraph data);
adrNode FindNode(Graph G, infoGraph data);
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2);
void DisconnectNode(adrNode Node1, adrNode Node2);
void DeleteNode(Graph &G, infoGraph X);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintBFS(Graph G, infoGraph StartInfo);
void PrintDFS(Graph G, infoGraph StartInfo);

#endif
```
File `graph.h` menjadi acuan deklarasi untuk program Graph pada bagian Guided. Tipe `infoGraph` ditetapkan sebagai karakter, sementara `adrNode` dan `adrEdge` digunakan sebagai pointer untuk menghubungkan elemen-elemen yang dialokasikan secara dinamis. Struktur `ElmNode` menyimpan data simpul, status kunjungan, daftar edge, dan pointer ke node berikutnya. Struktur `ElmEdge` menunjuk ke simpul tujuan dan edge selanjutnya. Di bagian akhir, fungsi-fungsi yang diperlukan untuk manipulasi graph dan traversal dideklarasikan agar dapat digunakan oleh file implementasi maupun program utama.

### 2. graph.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue> //library queue untuk BFS
#include <stack> //library stack untuk DFS

using namespace std;

// prosedur untuk mengeset first dari graph sebagai NULL
void CreateGraph(Graph &G)
{
    G.First = NULL;
}

// alokasi Node baru
adrNode AlokasiNode(infoGraph data)
{
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = data;
    nodeBaru->visited = 0; // isinya 0/1
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;
    return nodeBaru;
}

// alokasi Edge baru
adrEdge AlokasiEdge(adrNode nodeTujuan)
{
    adrEdge edgeBaru = new ElmEdge;
    edgeBaru->Node = nodeTujuan;
    edgeBaru->Next = NULL;
    return edgeBaru;
}

// Menambahkan Node ke dalam Graph
void InsertNode(Graph &G, infoGraph data)
{
    adrNode nodeBaru = AlokasiNode(data);
    if (G.First == NULL)
    {
        G.First = nodeBaru;
    }
    else
    {
        // konsepnya insert last
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != NULL)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeBaru;
    }
}

// function untuk mencari alamat Node berdasarkan infonya
adrNode FindNode(Graph G, infoGraph data)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        if (nodeBantu->info == data)
        {
            return nodeBantu;
        }
        nodeBantu = nodeBantu->Next;
    }
    return NULL;
}

// prosedur untuk menghubungkan dua Node (Undirected Graph)
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2)
{
    adrNode node1 = FindNode(G, info1);
    adrNode node2 = FindNode(G, info2);

    if (node1 != NULL && node2 != NULL)
    {
        // Hubungkan node1 ke node2
        adrEdge Edge1 = AlokasiEdge(node2);
        Edge1->Next = node1->firstEdge; // Insert First pada list edge
        node1->firstEdge = Edge1;

        // Hubungkan node2 ke node1 (Karena Undirected/Bolak-balik)
        adrEdge Edge2 = AlokasiEdge(node1);
        Edge2->Next = node2->firstEdge;
        node2->firstEdge = Edge2;
    }
    else
    {
        cout << "Node tidak ditemukan!" << endl;
    }
}

// prosedur untuk memutuskan hubungan dua node
void DisconnectNode(adrNode node1, adrNode node2)
{
    if (node1 != NULL && node2 != NULL)
    {
        adrEdge edgeBantu = node1->firstEdge;
        adrEdge PrevE = NULL;

        // Cari edge yang mengarah ke node2 di dalam list milik node1
        while (edgeBantu != NULL && edgeBantu->Node != node2)
        {
            PrevE = edgeBantu;
            edgeBantu = edgeBantu->Next;
        }

        if (edgeBantu != NULL)
        { // jika Edge ditemukan
            if (PrevE == NULL)
            {
                // Hapus edge pertama
                node1->firstEdge = edgeBantu->Next;
            }
            else
            {
                // Hapus edge di tengah/akhir
                PrevE->Next = edgeBantu->Next;
            }
            delete edgeBantu;
        }
    }
}

// prosedur untuk menghapus Node X beserta semua edge yang berhubungan dengannya
void DeleteNode(Graph &G, infoGraph X)
{
    // 1. Cari Node yang akan dihapus (nodeHapus)
    adrNode nodeHapus = FindNode(G, X);
    if (nodeHapus == NULL)
    {
        cout << "Node tidak ditemukan." << endl;
        return;
    }

    // 2. Hapus semua Edge yang MENGARAH ke nodeHapus (Incoming Edges)
    // cek setiap node di graph, apakah punya edge ke nodeHapus
    adrNode nodeLainnya = G.First;
    while (nodeLainnya != NULL)
    {
        DisconnectNode(nodeLainnya, nodeHapus); // putus hubungan nodeLainnya ke nodeHapus
        nodeLainnya = nodeLainnya->Next;
    }

    // 3. Hapus semua Edge yang KELUAR dari nodeHapus (Outgoing Edges)
    // Deallokasi list edge milik nodeHapus
    adrEdge edgeBantu = nodeHapus->firstEdge;
    while (edgeBantu != NULL)
    {
        adrEdge tempE = edgeBantu;
        edgeBantu = edgeBantu->Next;
        delete tempE;
    }
    nodeHapus->firstEdge = NULL;

    // 4. Hapus nodeHapus dari List Utama Graph
    if (G.First == nodeHapus)
    {
        // jika nodeHapus di awal
        G.First = nodeHapus->Next;
    }
    else
    {
        // jika nodeHapus di tengah/akhir
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != nodeHapus)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeHapus->Next;
    }

    // 5. delete nodeHapus
    delete nodeHapus;
}

// Menampilkan isi Graph (Adjacency List)
void PrintInfoGraph(Graph G)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        cout << "Node " << nodeBantu->info << " terhubung ke: ";
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            cout << edgeBantu->Node->info << " "; // Akses info dari node tujuan
            edgeBantu = edgeBantu->Next;
        }
        cout << endl;
        nodeBantu = nodeBantu->Next;
    }
}

// Reset status visited sebelum traversal
void ResetVisited(Graph &G)
{
    adrNode nodeReset = G.First;
    while (nodeReset != NULL)
    {
        nodeReset->visited = 0;
        nodeReset = nodeReset->Next;
    }
}

// traversal Breadth First Search / BFS (Menggunakan Queue)
void PrintBFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    queue<adrNode> Qyu;

    // Enqueue start
    Qyu.push(StartNode);
    StartNode->visited = 1;

    cout << "BFS Traversal: ";
    while (!Qyu.empty())
    {
        adrNode nodeBantu = Qyu.front();
        Qyu.pop();
        cout << nodeBantu->info << " - ";

        // Cek semua tetangga atau edge nya
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            if (edgeBantu->Node->visited == 0)
            {
                edgeBantu->Node->visited = 1;
                Qyu.push(edgeBantu->Node);
            }
            edgeBantu = edgeBantu->Next;
        }
    }
    cout << endl;
}

// Traversal Depth First Search / DFS (Menggunakan Stack)
void PrintDFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    stack<adrNode> Stak;

    Stak.push(StartNode);

    cout << "DFS Traversal: ";
    while (!Stak.empty())
    {
        adrNode nodeBantu = Stak.top();
        Stak.pop();

        if (nodeBantu->visited == 0)
        {
            nodeBantu->visited = 1;
            cout << nodeBantu->info << " - ";

            // masukkan tetangga ke stack
            adrEdge edgeBantu = nodeBantu->firstEdge;
            while (edgeBantu != NULL)
            {
                if (edgeBantu->Node->visited == 0)
                {
                    Stak.push(edgeBantu->Node);
                }
                edgeBantu = edgeBantu->Next;
            }
        }
    }
    cout << endl;
}
```
Pada `graph.cpp`, deklarasi dari header diwujudkan menjadi operasi yang dapat dijalankan. Pembuatan graph dilakukan dengan mengosongkan pointer awal, sedangkan alokasi node dan edge menggunakan `new`. Node baru ditempatkan pada bagian akhir daftar utama dan pencarian dilakukan dengan memeriksa data setiap node secara berurutan. `ConnectNode` membuat dua edge agar hubungan bersifat dua arah. Ketika sebuah node dihapus, edge yang mengarah ke node tersebut dan daftar edge miliknya dibersihkan sebelum node dilepas dari list utama. Fungsi traversal menggunakan penanda `visited`; BFS mengatur antrean dengan `queue`, sementara DFS mengatur proses kunjungan menggunakan `stack`.

### 3. main.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

int main()
{
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');

    // Hubungkan antar node
    ConnectNode(G, 'A', 'B');
    ConnectNode(G, 'A', 'D');
    ConnectNode(G, 'B', 'C');
    ConnectNode(G, 'D', 'C');
    ConnectNode(G, 'B', 'E');
    ConnectNode(G, 'C', 'E');
    ConnectNode(G, 'C', 'F');
    ConnectNode(G, 'E', 'F');

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ==" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    cout << endl;

    cout << "=== HAPUS NODE E ===" << endl;
    DeleteNode(G, 'E');
    if (FindNode(G, 'E') == NULL)
    {
        cout << "Node E berhasil terhapus" << endl;
    }
    else
    {
        cout << "Node E tidak berhasil terhapus" << endl;
    }
    cout << endl;

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ===" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    return 0;
}
```
Program utama membuat enam vertex berlabel A sampai F dan membangun beberapa koneksi dua arah di antara vertex tersebut. Setelah relasi terbentuk, daftar ketetanggaan ditampilkan agar struktur graph dapat diamati. Program kemudian menjalankan BFS dan DFS dari vertex A. Sebagai pengujian operasi penghapusan, vertex E dihapus, lalu `FindNode` dipakai untuk memeriksa apakah node tersebut sudah tidak ada. Tampilan graph dan hasil traversal dicetak kembali untuk memperlihatkan kondisi setelah perubahan.

## Unguided 

### 1. Buatlah ADT Graph tidak berarah file “graph.h”. Buatlah implementasi ADT Graph pada file “graph.cpp” dan cobalah hasil implementasi ADT pada file “main.cpp”. 

### graph.h
```C++
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);

#endif
```

### graph.cpp
```C++
#include "graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AlokasiNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AlokasiEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AlokasiNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode bantu = G.first;
        while (bantu->Next != NULL) {
            bantu = bantu->Next;
        }
        bantu->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->Next;
    }
    return NULL;
}

void ConnectNode(adrNode &N1, adrNode &N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = AlokasiEdge(N2);
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = AlokasiEdge(N1);
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        cout << "Node " << bantu->info << " terhubung dengan: ";
        adrEdge edgeBantu = bantu->firstEdge;
        if (edgeBantu == NULL) {
            cout << "(tidak ada)";
        } else {
            while (edgeBantu != NULL) {
                cout << edgeBantu->Node->info;
                if (edgeBantu->Next != NULL) {
                    cout << ", ";
                }
                edgeBantu = edgeBantu->Next;
            }
        }
        cout << endl;
        bantu = bantu->Next;
    }
}
```

### main.cpp
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode GNode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, GNode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(GNode, H);

    cout << "=== REPRESENTASI GRAPH (GAMBAR 14-14) ===" << endl;
    PrintInfoGraph(G);

    return 0;
}
```

### Output Unguided 1 :
![Screenshot Output Unguided 1](https://github.com/arvinihsnn/Praktikum-Struktur-Data-14/blob/main/Output-Unguided/Output-Unguided-1.png)

Percobaan pertama menghasilkan graph tidak berarah yang memuat delapan vertex, yaitu A sampai H. Ketiga file bekerja bersama: header menyiapkan struktur dan deklarasi fungsi, file implementasi mengatur alokasi serta hubungan antar node, sedangkan `main.cpp` membentuk koneksi sesuai ilustrasi pada soal. Setelah seluruh koneksi dibuat, `PrintInfoGraph` menampilkan tetangga dari masing-masing vertex. Hasil tersebut dapat digunakan untuk mengecek apakah setiap hubungan dua arah sudah tersimpan pada daftar edge yang sesuai.

### 2. Buatlah prosedur untuk menampilkan hasil penelusuran DFS. prosedur PrintDFS (Graph G, adrNode N);

### graph.h
```C++
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph G);
void PrintDFS(Graph G, adrNode N);

#endif
```

### graph.cpp
```C++
#include "graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AlokasiNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AlokasiEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AlokasiNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode bantu = G.first;
        while (bantu->Next != NULL) {
            bantu = bantu->Next;
        }
        bantu->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->Next;
    }
    return NULL;
}

void ConnectNode(adrNode &N1, adrNode &N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = AlokasiEdge(N2);
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = AlokasiEdge(N1);
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        cout << "Node " << bantu->info << " terhubung dengan: ";
        adrEdge edgeBantu = bantu->firstEdge;
        if (edgeBantu == NULL) {
            cout << "(tidak ada)";
        } else {
            while (edgeBantu != NULL) {
                cout << edgeBantu->Node->info;
                if (edgeBantu->Next != NULL) {
                    cout << ", ";
                }
                edgeBantu = edgeBantu->Next;
            }
        }
        cout << endl;
        bantu = bantu->Next;
    }
}

void ResetVisited(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        bantu->visited = 0;
        bantu = bantu->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL || N->visited == 1) {
        return;
    }

    N->visited = 1;
    cout << N->info << " ";

    adrEdge edgeBantu = N->firstEdge;
    while (edgeBantu != NULL) {
        if (edgeBantu->Node != NULL && edgeBantu->Node->visited == 0) {
            PrintDFS(G, edgeBantu->Node);
        }
        edgeBantu = edgeBantu->Next;
    }
}
```

### main.cpp
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode GNode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, GNode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(GNode, H);

    cout << "=== REPRESENTASI GRAPH (GAMBAR 14-14) ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    ResetVisited(G);
    cout << "=== PENELUSURAN DFS MULAI DARI NODE A ===" << endl;
    PrintDFS(G, A);
    cout << endl;

    return 0;
}
```

### Output Unguided 2 :
![Screenshot Output Unguided 2](https://github.com/arvinihsnn/Praktikum-Struktur-Data-14/blob/main/Output-Unguided/Output-Unguided-2.png)

Pada percobaan kedua, fungsi `PrintDFS` ditambahkan untuk memperlihatkan urutan kunjungan menggunakan metode Depth First Search. Fungsi menerima graph dan pointer simpul awal. Simpul yang belum dikunjungi akan ditandai melalui atribut `visited`, kemudian informasinya dicetak. Daftar edge diperiksa satu per satu; apabila ditemukan tetangga yang belum dikunjungi, fungsi memanggil dirinya sendiri dengan tetangga tersebut sebagai titik proses berikutnya. Mekanisme pemanggilan berulang ini membuat penelusuran bergerak ke jalur yang lebih dalam dan kembali ke cabang sebelumnya ketika tidak ada tetangga baru. `ResetVisited` dijalankan sebelum DFS agar pengujian dimulai dari status yang bersih.

### 3. Buatlah prosedur untuk menampilkanhasil penelusuran DFS. prosedur PrintBFS (Graph G, adrNode N);

### graph.h
```C++
#ifndef GRAPH_H_INCLUDED
#define GRAPH_H_INCLUDED

#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph X);
adrEdge AlokasiEdge(adrNode N);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode &N1, adrNode &N2);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph G);
void PrintDFS(Graph G, adrNode N);
void PrintBFS(Graph G, adrNode N);

#endif
```

### graph.cpp
```C++
#include "graph.h"

void CreateGraph(Graph &G) {
    G.first = NULL;
}

adrNode AlokasiNode(infoGraph X) {
    adrNode P = new ElmNode;
    P->info = X;
    P->visited = 0;
    P->firstEdge = NULL;
    P->Next = NULL;
    return P;
}

adrEdge AlokasiEdge(adrNode N) {
    adrEdge E = new ElmEdge;
    E->Node = N;
    E->Next = NULL;
    return E;
}

void InsertNode(Graph &G, infoGraph X) {
    adrNode P = AlokasiNode(X);
    if (G.first == NULL) {
        G.first = P;
    } else {
        adrNode bantu = G.first;
        while (bantu->Next != NULL) {
            bantu = bantu->Next;
        }
        bantu->Next = P;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        if (bantu->info == X) {
            return bantu;
        }
        bantu = bantu->Next;
    }
    return NULL;
}

void ConnectNode(adrNode &N1, adrNode &N2) {
    if (N1 != NULL && N2 != NULL) {
        adrEdge edge1 = AlokasiEdge(N2);
        edge1->Next = N1->firstEdge;
        N1->firstEdge = edge1;

        adrEdge edge2 = AlokasiEdge(N1);
        edge2->Next = N2->firstEdge;
        N2->firstEdge = edge2;
    }
}

void PrintInfoGraph(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        cout << "Node " << bantu->info << " terhubung dengan: ";
        adrEdge edgeBantu = bantu->firstEdge;
        if (edgeBantu == NULL) {
            cout << "(tidak ada)";
        } else {
            while (edgeBantu != NULL) {
                cout << edgeBantu->Node->info;
                if (edgeBantu->Next != NULL) {
                    cout << ", ";
                }
                edgeBantu = edgeBantu->Next;
            }
        }
        cout << endl;
        bantu = bantu->Next;
    }
}

void ResetVisited(Graph G) {
    adrNode bantu = G.first;
    while (bantu != NULL) {
        bantu->visited = 0;
        bantu = bantu->Next;
    }
}

void PrintDFS(Graph G, adrNode N) {
    if (N == NULL || N->visited == 1) {
        return;
    }

    N->visited = 1;
    cout << N->info << " ";

    adrEdge edgeBantu = N->firstEdge;
    while (edgeBantu != NULL) {
        if (edgeBantu->Node != NULL && edgeBantu->Node->visited == 0) {
            PrintDFS(G, edgeBantu->Node);
        }
        edgeBantu = edgeBantu->Next;
    }
}

void PrintBFS(Graph G, adrNode N) {
    if (N == NULL) {
        return;
    }

    const int MAX_QUEUE = 100;
    adrNode queueArr[MAX_QUEUE];
    int front = 0;
    int rear = 0;

    N->visited = 1;
    queueArr[rear++] = N;

    while (front < rear) {
        adrNode current = queueArr[front++];
        cout << current->info << " ";

        adrEdge edgeBantu = current->firstEdge;
        while (edgeBantu != NULL) {
            if (edgeBantu->Node != NULL && edgeBantu->Node->visited == 0) {
                edgeBantu->Node->visited = 1;
                if (rear < MAX_QUEUE) {
                    queueArr[rear++] = edgeBantu->Node;
                }
            }
            edgeBantu = edgeBantu->Next;
        }
    }
}
```

### main.cpp
```C++
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');
    InsertNode(G, 'G');
    InsertNode(G, 'H');

    adrNode A = FindNode(G, 'A');
    adrNode B = FindNode(G, 'B');
    adrNode C = FindNode(G, 'C');
    adrNode D = FindNode(G, 'D');
    adrNode E = FindNode(G, 'E');
    adrNode F = FindNode(G, 'F');
    adrNode GNode = FindNode(G, 'G');
    adrNode H = FindNode(G, 'H');

    ConnectNode(A, B);
    ConnectNode(A, C);
    ConnectNode(B, D);
    ConnectNode(B, E);
    ConnectNode(C, F);
    ConnectNode(C, GNode);
    ConnectNode(D, H);
    ConnectNode(E, H);
    ConnectNode(F, H);
    ConnectNode(GNode, H);

    cout << "=== REPRESENTASI GRAPH (GAMBAR 14-14) ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    ResetVisited(G);
    cout << "=== PENELUSURAN DFS MULAI DARI NODE A ===" << endl;
    PrintDFS(G, A);
    cout << endl << endl;

    ResetVisited(G);
    cout << "=== PENELUSURAN BFS MULAI DARI NODE A ===" << endl;
    PrintBFS(G, A);
    cout << endl;

    return 0;
}
```

Percobaan ketiga menambahkan prosedur `PrintBFS` untuk menelusuri graph secara melebar. Antrean dibuat menggunakan array berisi pointer `adrNode`, dengan `front` sebagai posisi elemen yang akan diambil dan `rear` sebagai posisi penambahan berikutnya. Node awal diberi tanda sudah dikunjungi lalu dimasukkan ke antrean. Selama antrean belum kosong, program mengambil simpul dari bagian depan, mencetak informasinya, dan memeriksa daftar edge milik simpul tersebut. Tetangga yang belum dikunjungi ditandai dan dimasukkan ke bagian belakang antrean. Dengan demikian, simpul-simpul yang berdekatan dengan titik awal diproses sebelum simpul pada tingkat berikutnya.

## Kesimpulan
Dari rangkaian praktikum modul Graph, dapat dipelajari bahwa struktur graph digunakan untuk menyatakan relasi antar simpul yang tidak harus mengikuti pola hierarki. Penerapan multi linked list memperlihatkan bagaimana vertex disimpan pada daftar utama, sedangkan edge dikelola melalui daftar hubungan pada setiap vertex. Operasi seperti membuat graph, menambahkan dan mencari node, menghubungkan simpul, serta menampilkan daftar ketetanggaan dapat diterapkan dengan bantuan pointer.

Praktikum ini juga memperlihatkan perbedaan cara kerja dua algoritma traversal. DFS bergerak menyusuri cabang terlebih dahulu dan dapat diterapkan melalui pemanggilan rekursif, sedangkan BFS memanfaatkan antrean untuk memproses simpul berdasarkan tingkat kedekatannya dari titik awal. Atribut `visited` berperan penting untuk mencegah kunjungan berulang. Melalui percobaan tersebut, penggunaan struktur multi linked list, pointer, queue, stack, dan rekursi dapat dipahami sebagai bagian yang saling mendukung dalam pengolahan graph.

## Referensi
[1] Fakultas Ilmu Komputer Universitas Lancang Kuning. (2025, 15 Juli). *Perbedaan Struktur Data Tree dan Graph: Pengertian, Karakteristik, Contoh, dan Implementasinya*. Diakses pada 17 Desember 2026 melalui https://fasilkom.unilak.ac.id/berita/detail/perbedaan-struktur-data-tree-dan-graph.
