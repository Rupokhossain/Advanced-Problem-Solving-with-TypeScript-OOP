# TypeScript OOP-এর ৪টি স্তম্ভ: বড় প্রজেক্টে জটিলতা কমানোর রহস্য 

### ভূমিকা (Introduction): 
যখন আমরা ছোট কোনো প্রজেক্টে কাজ করি, তখন সাধারণ ফাংশন দিয়ে কাজ চালানো যায়। কিন্তু প্রজেক্ট যখন বড় হয় (Large-scale), তখন কোড ম্যানেজ করা এবং জটিলতা কমানো অনেক কঠিন হয়ে পড়ে। এখানেই কাজে আসে **Object-Oriented Programming (OOP)**। টাইপস্ক্রিপ্টে OOP-এর ৪টি প্রধান স্তম্ভ— **Inheritance, Polymorphism, Abstraction,** এবং **Encapsulation**—আমাদের কোডকে আরও বেশি গোছানো, নিরাপদ এবং পরিবর্তনযোগ্য করে তোলে। 

এই ব্লগে আমরা জানবো এই ৪টি স্তম্ভ কীভাবে বড় প্রজেক্টের জটিলতা কমায়।


## ১. Inheritance (উত্তরাধিকার): কোড রিউজেবিলিটি:
**Inheritance** আমাদের একটি বিদ্যমান ক্লাসের (Parent Class) বৈশিষ্ট্যগুলো অন্য একটি ক্লাসে (Child Class) ব্যবহার করার সুযোগ দেয়। এর ফলে আমাদের একই কোড বারবার লিখতে হয় না। 
**বড় প্রজেক্টে সুবিধা:** ধরুন একটি সিস্টেমে ইউজার, এডমিন এবং সুপার-এডমিন আছে। সবারই নাম এবং ইমেইল থাকে। আমরা শুধু একবার `User` ক্লাসে এগুলো লিখে বাকিদের ক্ষেত্রে তা `extends` করে দিতে পারি। এতে কোড ডুপ্লিকেশান কমে।

```typescript
class User {
 name: string;
 email: string;

  constructor( name: string, email: string) {
    this.name = name;
    this.email = email;
  }
}

class Admin extends User {

   adminLevel: number;

  constructor(name: string, email: string, adminLevel: number) {
    super(name, email);
    this.adminLevel = adminLevel;
  }
}

```

## ২. Encapsulation (তথ্য গোপনীয়তা): ডাটা সিকিউরিটি:
Encapsulation মানে হলো ক্লাসের অভ্যন্তরীণ ডাটা লুকিয়ে রাখা এবং শুধুমাত্র প্রয়োজনীয় অংশটুকু বাইরের জন্য উন্মুক্ত করা। আমরা private, protected এবং public মডিফায়ার ব্যবহার করে এটি করি।

বড় প্রজেক্টে সুবিধা: এটি নিশ্চিত করে যে বাইরের কেউ ভুল করে আপনার ক্লাসের কোনো সেন্সিটিভ ডাটা (যেমন: পাসওয়ার্ড বা ব্যালেন্স) পরিবর্তন করতে পারবে না।

```typescript
class BankAccount {
  private _balance: number = 0; // এটি বাইরের কেউ সরাসরি দেখতে পারবে না

  public deposit(amount: number) {
    if (amount > 0) this._balance += amount;
  }

  get balance() { return this._balance; }
}
```

## ৩. Polymorphism (বহুরূপিতা): বা Flexibility:

Polymorphism মানে হলো একই মেথড ভিন্ন ভিন্ন ক্লাসে ভিন্ন ভিন্ন ভাবে কাজ করা। এটি মেথড ওভাররাইডিং (Method Overriding) এর মাধ্যমে করা হয়।


```typescript
class Animal {
  makeSound() { console.log("Some sound..."); }
}

class Dog extends Animal {
  makeSound() { console.log("Ghew Ghew!"); }
}

class Cat extends Animal {
  makeSound() { console.log("Meow Meow!"); }
}
```

## ৪. Abstraction (জটিলতা লুকানো): Simplification:

Abstraction হলো বড় কোনো সিস্টেমের জটিল লজিকগুলো ভেতরে লুকিয়ে রেখে ইউজারের সামনে শুধু সহজ ইন্টারফেস তুলে ধরা। আমরা abstract class বা interface ব্যবহার করে এটি করি।

```typescript
abstract class Device {
  abstract turnOn(): void;
  checkBattery() { 
    console.log("Battery OK!");
    }
}

class Laptop extends Device {
  turnOn() { 
    console.log("Laptop is booting up...");
    }
}
```

## উপসংহার (Conclusion):
বড় আকারের সফটওয়্যার ডেভেলপমেন্টে এই ৪টি পিলারের সঠিক ব্যবহার কোডের জটিলতা অনেকাংশেই কমিয়ে দেয়। Inheritance কোড কমায়, Encapsulation নিরাপত্তা দেয়, Polymorphism নমনীয়তা যোগ করে এবং Abstraction জটিলতা সহজ করে তোলে। এই কনসেপ্টগুলো মাস্টার করার মাধ্যমেই একজন ডেভেলপার সাধারণ কোডার থেকে একজন সফটওয়্যার ইঞ্জিনিয়ারে রূপান্তরিত হন।