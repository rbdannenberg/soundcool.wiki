# Problem Statement

*Performances* are sets of users controlling a replicated project. Performances allow multiple users to share the control of a project and to hear very simpler high-quality sound, which is created locally for each user. Local parameter changes are transmitted to all other instances of the project within the performance.

Local parameter changes take effect immediately in the local project. Changes are relayed through the server to all other project instances within the performance and take effect as soon as they are received.

If two users change the same parameter, a race condition is created: Suppose User1 changes a value to V1 and then User2 changes it to V2. User1 will see the change to V1 immediately, and after network delay, will see it change to V2. User2 can either see the change to V1 just before the local change to V2, with a final value of V2. Or, User2 can change to V2 just before V1 arrives, with a final value of V1. Thus, there is a "race" that determines the final value.

This is *unacceptable* because the sound generated for User1 and User2 could be *very* different. Our goal is to limit sound differences to momentary discrepancies due to network delay. There can still be longer-lasting differences due to internal state such as order of random number generators, oscillator phase, etc., but we will not try to eliminate these differences.

# Solution

Standard approaches to race conditions including mutual exclusion, transactions with roll-back, and timestamps. We will take a timestamp approach.

Every parameter will have a current value and timestamp pair: (V,T). Let's assume for now that everyone is precisely synchronized. Update messages will contain a copy of the pair that we will rename to (Vu,Tu) for "value update, time update). When an update (Vu,Tu) arrives, we replace (V,T) if Tu > T. Otherwise, (Vu,Tu) is ignored. 

Notice what happens in our "race condition". Starting with two users changing their values to (V1,T1) and (V2,T2), each pair is sent to the other user. Assuming T1 is not T2, then both users end up with the same pair -- the one with the greater timestamp. (If timestamps are equal, we can break the tie by giving priority to the user with the higher IP address, for example, since these are unique.)

