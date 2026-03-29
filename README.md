# Ticket-master
In this problem we will see how an booking application designed

Core functionalities:
1.User able to view events
2.User able to search for a particular events based on parameters
3.User able to book the ticket for an event

Non-functional requirements:
1.Latency-- user searching for events shoulg get the reponse quickly
2.Consistency: Might happen mutilple uers book same seat for a event
3.Sclable:

Core entities:
1.User
2.Booking-- booking id, status, user_id
3.Event-- event_id, name, description
4. ticket-- ticket_id, event_id, seats, pricing, staus:available/sold

Api designing:
1.Get request
/events/eventid:?
res{
     eventname;
     event description:

     }

 2.Get request for searching for an event based upon location
 /events/lat=? & long=lon/

3. Post request for booking the tickets
   /events/event:id/tickets/

High-Level Disigning;


