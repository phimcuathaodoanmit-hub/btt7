#include <iostream>
using namespace std;

struct Node {
    int coeff; 
    int exp;   
    Node* next;
};

// Hàm thêm hạng tử vào danh sách
void insert(Node*& head, int c, int e) {
    Node* p = new Node{c, e, nullptr};
    if (!head) head = p;
    else {
        Node* cur = head;
        while (cur->next) cur = cur->next;
        cur->next = p;
    }
}

// Hàm cộng hai đa thức
Node* addPoly(Node* p1, Node* p2) {
    Node* result = nullptr;
    while (p1 && p2) {
        if (p1->exp == p2->exp) {
            insert(result, p1->coeff + p2->coeff, p1->exp);
            p1 = p1->next; p2 = p2->next;
        } else if (p1->exp > p2->exp) {
            insert(result, p1->coeff, p1->exp);
            p1 = p1->next;
        } else {
            insert(result, p2->coeff, p2->exp);
            p2 = p2->next;
        }
    }
    while (p1) { insert(result, p1->coeff, p1->exp); p1 = p1->next; }
    while (p2) { insert(result, p2->coeff, p2->exp); p2 = p2->next; }
    return result;
}
