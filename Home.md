#include <iostream>

using namespace std;

class User{
public:
    int id;
    string name;
    int age;
    string gender;
    User() {}
    Virtual PrintDetails()=0;
};

class Patient:public User{
};

class Prescription{
public:
    int presId;
    Patient* p;
    bool medication;
    string drug;
    string dosage;
    Prescription(){}
    Prescription(int presId,bool medication,string drug,string dose)
    {
        this->presId=presId;
        this->medication=medication;
        this->drug=drug;
        this-dose=dose;
    }
    void printDetails()
    {
        cout<<presId<<medication<<drug<<dosage<<p->endl;
    }
};

class Doctor:public User{
public:
    string specialization;
    string qualification;
    prescreption *pres;
    Doctor() {}
    Doctor(int id,string name,int age,string specialization,string qualification)=User(int id,string name,int age)
    {
        this->specialization=specialization;
        this->qualification=qualification;
    }
    void PrescribeMedication()
    {
        if(pres->medication==yes)
        {
            //test
        }
    }
};